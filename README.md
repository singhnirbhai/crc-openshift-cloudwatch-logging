# Forwarding Red Hat OpenShift Local (CRC) Logs to AWS CloudWatch

End-to-end guide and Kubernetes/OpenShift manifests for forwarding **Application**, **Infrastructure**, and **Audit** logs from a **Red Hat OpenShift Local (CodeReady Containers / CRC)** cluster to **Amazon CloudWatch Logs** using the **Red Hat OpenShift Logging Operator v6.x** (`observability.openshift.io/v1`) and the **Vector** log collector.

---

## Architecture Overview

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                Red Hat OpenShift Local (CRC Single-Node Cluster)             │
│                                                                              │
│  ┌──────────────────────┐  ┌──────────────────────┐  ┌────────────────────┐  │
│  │   Application Logs   │  │ Infrastructure Logs  │  │     Audit Logs     │  │
│  │ (Workload Containers │  │ (Systemd Journal,    │  │ (Kube/OpenShift    │  │
│  │  in User Namespaces) │  │  Kubelet, System NS) │  │  API Audit Trail)  │  │
│  └──────────┬───────────┘  └──────────┬───────────┘  └─────────┬──────────┘  │
│             └─────────────────────────┼────────────────────────┘             │
│                                       ▼                                      │
│              ┌─────────────────────────────────────────────────┐             │
│              │   Namespace: openshift-logging                  │             │
│              │   • ClusterLogForwarder (instance)              │             │
│              │   • Vector Collector Pod (SA: collector)        │             │
│              │   • Secret: cloudwatch-credentials              │             │
│              └────────────────────────┬────────────────────────┘             │
└───────────────────────────────────────┼──────────────────────────────────────┘
                                        │ HTTPS (AWS CloudWatch Logs API)
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     AWS CloudWatch Logs (Region: ap-south-1)                 │
│                                                                              │
│   Dynamic Group Routing: groupName: '{.log_type||"missing"}'                 │
│   ├── Log Group: application     (Pod stdout/stderr streams)                 │
│   ├── Log Group: infrastructure  (Node journald & openshift-* pod logs)      │
│   └── Log Group: audit           (OpenShift, Kubernetes & OVN audit events)  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```text
.
├── README.md
└── manifests/
    ├── clf-cloudwatch.yaml        # ClusterLogForwarder (observability.openshift.io/v1)
    └── iam-cloudwatch-policy.json # Least-privilege AWS IAM policy for CloudWatch Logs
```

---

## Prerequisites

1. **Red Hat OpenShift Local (`crc`)** installed along with a valid Red Hat pull secret.
2. **OpenShift CLI (`oc`)** installed and added to your `PATH`.
3. **Host Resources:** At least **16 GB RAM** and **4+ vCPUs** available for the CRC virtual machine so the OpenShift control plane and Vector logging collector run smoothly.
4. **AWS Account & IAM Credentials:** An IAM user with programmatic access (`aws_access_key_id` and `aws_secret_access_key`) granted permissions defined in [`manifests/iam-cloudwatch-policy.json`](./manifests/iam-cloudwatch-policy.json).

---

## Step-by-Step Implementation Walkthrough

### Step 1: Configure, Initialize, and Start OpenShift Local (CRC)

Allocate sufficient memory (`16384 MB` / 16 GB) to the CRC virtual machine so that installing Operators and running log collector pods does not trigger node memory pressure, then set up and start the cluster:

```bash
# Allocate 16 GB RAM to the CRC VM
crc config set memory 16384

# Initialize host prerequisites and networking for CRC
crc setup

# Start the local OpenShift cluster
crc start
```

**What this step does:**
- `crc config set memory 16384` updates `~/.crc/crc.json` so the OpenShift VM boots with 16 GB RAM instead of the minimal default.
- `crc setup` configures the hypervisor (`vfkit` on macOS / `libvirt` on Linux), virtual network sockets, and DNS resolution for `*.crc.testing`.
- `crc start` launches the single-node OpenShift cluster and prints the `kubeadmin` credentials and API URL (`https://api.crc.testing:6443`).

---

### Step 2: Authenticate to the OpenShift Cluster via `oc`

Log in to the cluster with cluster-administrator privileges using the `kubeadmin` account:

```bash
oc login -u kubeadmin -p <KUBEADMIN_PASSWORD> https://api.crc.testing:6443
```

**What this step does:**
- Authenticates your local `oc` CLI session against the OpenShift API server and updates `~/.kube/config` with an admin token, which is required to install cluster-scoped Operators, create `ClusterRoleBindings`, and configure `ClusterLogForwarder`.

---

### Step 3: Install the Red Hat OpenShift Logging Operator

1. Open the OpenShift Web Console (`crc console`) and log in as `kubeadmin`.
2. Navigate to **Operators** -> **OperatorHub**.
3. Search for **Red Hat OpenShift Logging** and click **Install**.
4. Keep the default recommended installation settings (target namespace: `openshift-logging`, update channel: `stable-6.x`) and complete the installation.
5. Verify from the terminal that the operator pod is running inside `openshift-logging`:

```bash
oc get all -n openshift-logging
```

**What this step does:**
- Deploys the **Cluster Logging Operator** inside the `openshift-logging` namespace and registers the `ClusterLogForwarder` Custom Resource Definition (`observability.openshift.io/v1`), which manages **Vector** collector DaemonSets across cluster nodes.

---

### Step 4: Create the AWS CloudWatch Credentials Secret

Attach the IAM permissions in [`manifests/iam-cloudwatch-policy.json`](./manifests/iam-cloudwatch-policy.json) to an AWS IAM user, then store its Access Key ID and Secret Access Key in a Kubernetes `Secret` inside `openshift-logging`:

```bash
oc create secret generic cloudwatch-credentials \
  -n openshift-logging \
  --from-literal=aws_access_key_id=<YOUR_AWS_ACCESS_KEY_ID> \
  --from-literal=aws_secret_access_key=<YOUR_AWS_SECRET_ACCESS_KEY>
```

**What this step does:**
- Securely stores AWS credentials as base64-encoded Secret keys (`aws_access_key_id` and `aws_secret_access_key`) in `openshift-logging` so the Vector collector pods can authenticate against the regional AWS CloudWatch Logs endpoint without hardcoding secrets in YAML manifests.

---

### Step 5: Create the Collector ServiceAccount and Bind RBAC ClusterRoles

In OpenShift Logging v6 (`observability.openshift.io/v1`), the default log collector does not run with implicit wildcard permissions. You must create a dedicated `ServiceAccount` and explicitly grant it permission to read each log category:

```bash
# Create a dedicated ServiceAccount for the Vector log collector
oc create sa collector -n openshift-logging

# Grant permissions to collect application, infrastructure, and audit logs
oc adm policy add-cluster-role-to-user collect-application-logs -z collector -n openshift-logging
oc adm policy add-cluster-role-to-user collect-infrastructure-logs -z collector -n openshift-logging
oc adm policy add-cluster-role-to-user collect-audit-logs -z collector -n openshift-logging
```

**What this step does:**
- `oc create sa collector` creates the identity under which the Vector collector pods run.
- `collect-application-logs` authorizes reading container logs from standard user/developer namespaces.
- `collect-infrastructure-logs` authorizes reading node `journald` system logs (`kubelet`, `crio`, OS kernel) and control-plane namespaces (`openshift-*`, `kube-*`, `default`).
- `collect-audit-logs` authorizes reading host audit files (`/var/log/kube-apiserver/audit.log`, `/var/log/oauth-apiserver/audit.log`, `/var/log/ovn/acl-audit-log.log`, and Linux auditd logs).

---

### Step 6: Configure and Apply the `ClusterLogForwarder` Resource

Create and apply [`manifests/clf-cloudwatch.yaml`](./manifests/clf-cloudwatch.yaml):

```yaml
apiVersion: observability.openshift.io/v1
kind: ClusterLogForwarder
metadata:
  name: instance
  namespace: openshift-logging
spec:
  serviceAccount:
    name: collector
  outputs:
    - name: cw-output
      type: cloudwatch
      cloudwatch:
        region: ap-south-1
        groupName: '{.log_type||"missing"}'
        authentication:
          type: awsAccessKey
          awsAccessKey:
            keyId:
              key: aws_access_key_id
              secretName: cloudwatch-credentials
            keySecret:
              key: aws_secret_access_key
              secretName: cloudwatch-credentials
  pipelines:
    - name: all-logs-to-cloudwatch
      inputRefs:
        - application
        - infrastructure
        - audit
      outputRefs:
        - cw-output
```

Apply the manifest and verify that the collector pods start cleanly:

```bash
# Apply the ClusterLogForwarder configuration
oc apply -f manifests/clf-cloudwatch.yaml

# Check ClusterLogForwarder validation & readiness conditions
oc get clusterlogforwarder instance -n openshift-logging

# Verify that Vector collector pods are Running
oc get pods -n openshift-logging

# Stream live collector logs to confirm healthy connection to AWS CloudWatch
oc logs -l app.kubernetes.io/component=collector -n openshift-logging --tail=100 -f
```

**What this step does:**
- Uses the `observability.openshift.io/v1` API to bind the `collector` ServiceAccount to a single forwarding pipeline (`all-logs-to-cloudwatch`).
- Collects all three built-in input sources (`application`, `infrastructure`, `audit`) and ships them to `cw-output` (`ap-south-1`).
- `groupName: '{.log_type||"missing"}'` evaluates each log record's `.log_type` field dynamically, automatically organizing logs into three distinct CloudWatch Log Groups: `application`, `infrastructure`, and `audit`.
- Inspecting `oc logs -l app.kubernetes.io/component=collector` confirms there are no AWS authentication, region, or RBAC errors.

---

### Step 7: Generate Test Events Across All Three Log Categories & Verify in CloudWatch

To prove that every pipeline input (`application`, `infrastructure`, and `audit`) is actively delivered to AWS CloudWatch, generate controlled test events for each log type:

#### 7.1 Test Application Logs (`application` Log Group)
Create a dedicated test project (`rca-lab`) and run a pod (`checkout-api`) that emits `INFO` and `ERROR` events before exiting with a non-zero status:

```bash
oc new-project rca-lab

oc run checkout-api --image=busybox --restart=Never -n rca-lab -- sh -c '
  echo "INFO: Checkout request received for order #ORD-8841";
  sleep 1;
  echo "ERROR: Checkout API failed with HTTP 500 - PaymentGatewayTimeoutException at CheckoutController.processPayment(CheckoutController.java:142) caused by Connection timed out to payment.internal:8443";
  exit 1
'
```

#### 7.2 Test Infrastructure / Node Journal Logs (`infrastructure` Log Group)
SSH into the CRC OpenShift node and inject a simulated `kubelet` error directly into `systemd-journald` via `logger`:

```bash
crc ssh -- "sudo logger -p local0.err -t kubelet 'Node pressure simulation: disk/memory warning on crc node'"
```

#### 7.3 Test API Audit Logs (`audit` Log Group)
Create and delete a Kubernetes `Secret` in `rca-lab` to generate sensitive API server audit trail records:

```bash
oc create secret generic payment-api-key --from-literal=api_key=sk_live_demo_123 -n rca-lab
oc delete secret payment-api-key -n rca-lab
```

#### 7.4 Verify in AWS CloudWatch Console
1. Open the **AWS Management Console** -> **CloudWatch** -> **Logs** -> **Log groups** (ensure region **`ap-south-1`** is selected).
2. Confirm that three Log Groups have been automatically created:
   - **`application`** — contains the `rca-lab` `checkout-api` container log stream with the `ORD-8841` and `PaymentGatewayTimeoutException` entries.
   - **`infrastructure`** — contains node journald and system namespace streams including the `Node pressure simulation` message tagged `kubelet`.
   - **`audit`** — contains OpenShift/Kubernetes API audit JSON events recording the creation and deletion of the `payment-api-key` Secret.

---

### Step 8: Cleanup & Stop CRC

Once verification is complete, remove the test project and logging resources to stop ongoing CloudWatch ingestion charges and shut down the local CRC VM:

```bash
# Delete the test namespace and workloads
oc delete project rca-lab

# Remove the ClusterLogForwarder, AWS credentials Secret, and ServiceAccount
oc delete clusterlogforwarder instance -n openshift-logging
oc delete secret cloudwatch-credentials -n openshift-logging
oc delete sa collector -n openshift-logging

# Stop the local OpenShift VM to release host RAM and CPU
crc stop
```

---

## Troubleshooting Quick Reference

| Symptom | Cause | Resolution |
| :--- | :--- | :--- |
| Collector pods do not spawn after `oc apply` | `ClusterLogForwarder` failed validation | Run `oc describe clusterlogforwarder instance -n openshift-logging` and verify `status.conditions` for RBAC or secret reference errors. |
| `AccessDeniedException` in collector pod logs | IAM user lacks CloudWatch write permissions | Attach [`manifests/iam-cloudwatch-policy.json`](./manifests/iam-cloudwatch-policy.json) to the IAM user and verify the Secret keys in `cloudwatch-credentials`. |
| Logs not visible in AWS Console | Viewing a different AWS Region | Switch the CloudWatch Console region selector to **`ap-south-1`** (matching `spec.outputs[].cloudwatch.region`). |
| CRC VM crashes or pods stay `Pending` | Insufficient VM memory | Stop CRC, run `crc config set memory 16384`, and start CRC again. |
