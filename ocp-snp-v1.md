## Enabling SNP CoCo with OCP 4.16 (SNO Cluster) on Bare Metal

### 1) Enable SEV-SNP on the Host

If SEV-SNP is not enabled on the host, update the [BIOS settings](https://github.com/AMDESE/AMDSEV/tree/snp-latest#prepare-host) (according to vendor instructions) and install/upgrade the [SEV-SNP firmware](https://github.com/AMDESE/AMDSEV/tree/snp-latest?tab=readme-ov-file#upgrade-sev-firmware).  

### 2)	Install OCP (OpenShift Container Platform) 4.16 on the Host
Login to [Red Hat Hybrid Console](https://console.redhat.com/) and create OCP SNO (Single Node OpenShift) cluster (with OpenShift 4.16) on x86 Bare Metal using the Assisted Installer. Ensure that you can access the cluster and the node.  

### 3)	Install OSC (OpenShift Sandboxed Containers) operator with SNP Capable RHCOS layered image
Access the node using ssh and do the following.
#### 1. Label the node with coco=true (as suggested in [CoCo baremetal on OpenShift using upstream code document](https://docs.google.com/document/d/1wAsrcIpcdwE54aqwsArXejekjLBd59aOyiLYMfOZFq4)).
```
$ oc label node <nodename> coco=true
```
#### 2. Clone the coco-install repository.
```
$ git clone https://github.com/bpradipt/coco-install  
```
#### 3. Build SNP Capable RHCOS layered image (if not built)
```
$ cd coco-install/misc/rhcos-layer
```
* Update the file `snp/Containerfile` if needed. It includes the following. 
  * Installation of kernel and qemu-kvm package supporting creation and attestation of SNP CoCo.
  * Installation of the kata-containers package including the following.
    *  Kata Shim modified with [Ryan’s fix](https://github.com/ryansavino/kata-containers/tree/rhel95-snp-testing).
    *  Initrd with [OpenShift [test] pause container](http://quay.io/bpradipt/okd-pause) .
    *  Kata SNP config file pointing to the right `qemu`, `initrd` and `ovmf`.
* Build the image (as suggested at [Creating RHCOS Layer page](https://github.com/bpradipt/coco-install/tree/main/misc/rhcos-layer) ) and push it to a repository.

#### 4. Install OSC operator with SNP Capable RHCOS layered image 
```
$ cd coco-install/baremetal-coco
```
* Verify the path of SNP Capable RHCOS layered image to be used as the value of `osImageURL` in the file `layeredimage-cm-snp.yaml`. One could use the RHCOS layered image `quay.io/niteesh/rhcos-layer/ocp-4.16.19:rh95-snp` which is built using [RH9.5 beta kernel with SNP attestation patch](https://people.redhat.com/~bdas/rhel-9) and [kata-containers package](https://github.com/niteeshkd/ocp-snp-coco/raw/refs/heads/main/data/ocp_kata-static-3.9.0-amd64.tar.xz) (built on top of [kata release 3.9.0 tarball](https://github.com/kata-containers/kata-containers/releases/download/3.9.0/kata-static-3.9.0-amd64.tar.xz) ) .
* Get the pull secret needed to run `./install.sh`
```
$ oc get -n openshift-config secret/pull-secret -ojson | jq -r '.data.".dockerconfigjson"' | base64 -d | jq '.' > $HOME/pull-secret.json
```
```
$ ./install.sh -t snp 
```
* It does the following.
  * Apply the operator manifests for namespace, operator group, catalog, subscription etc.
  * Create CoCo feature gate ConfigMap
  * Create Layered Image FG ConfigMap
  * Create Kataconfig
  * Create runtimeclass for non-TEE and SNP containers.
* The system will reboot by itself. Once the system is rebooted, verify the presence of `kata-snp` runtimeclass.
```
$ oc get runtimeclass
```
**Note:** If `kata-snp` runtimeclass is not present, rerun `./intsall.sh -t snp` and then verify the presence of `kata-snp` runtimeclass.

* Ensure that `openshift-sandbox-containers-operator` pods are running.
```
$ oc get pods -n openshift-sandboxed-containers-operator
```
**Note:** If any pod of `openshift-sandbox-containers-operator` is not running, try **disabling SELinux** and then reboot the system. In our case, `openshift-sandboxed-containers-monitor-*` did not start and showed the error `runc create failed: unable to start container process: error during container init: write /proc/self/attr/keycreate: invalid argument`. The error disappeared after disabling the SELinux and rebooting the system.
```
$ sudo sed -i -e 's/SELINUX=/SELINUX=disabled #/g' /etc/selinux/config
$ sudo systemctl reboot
```
### 4)	Install Node Feature Discovery 
Install the NFD operator by creating its namespace, operator group and subscription as mentioned in steps 1-8 under section [install-node-feature-discovery](https://gist.github.com/fidencio/f091912a8c6fcd2511955f8bc088264e#install-node-feature-discovery) of the document [Red Hat OpenShift 4.16 + TDX baremetal enablement -- SINGLE NODE](https://gist.github.com/fidencio/f091912a8c6fcd2511955f8bc088264e) and then do the following.
#### 1. Create NodeFeatureDiscovery CR instance
 ```
$ cat << EOF >> ocp-snp-nfd-instance.yaml
apiVersion: nfd.openshift.io/v1
kind: NodeFeatureDiscovery
metadata:
  name: nfd-instance
  namespace: openshift-nfd
spec:
  operand:
    image: registry.redhat.io/openshift4/ose-node-feature-discovery-rhel9:v4.16
    imagePullPolicy: Always
  workerConfig:
    configData: |
EOF

$ oc apply -f  ocp-snp-nfd-instance.yaml
```
#### 2. Create NodeFeatureRule CR instance
 ```
$ cat << EOF >> ocp-snp-node-feature-rules.yaml
apiVersion: nfd.openshift.io/v1alpha1
kind: NodeFeatureRule
metadata:
  name: amd-sev-snp
  namespace: openshift-nfd
spec:
  rules:
    - name: "amd.sev-snp"
      labels:
        "feature.node.kubernetes.io/amd-sev-snp": "true"
      extendedResources:
        sev-snp.amd.com/esids: "@cpu.security.sev.encrypted_state_ids"
      matchFeatures:
        - feature: cpu.security
          matchExpressions:
            sev.snp.enabled: {op: Exists}
EOF

$ oc apply -f  ocp-snp-node-feature-rules.yaml
```
#### 3. Update SNP RuntimeClass CR instance
 ```
$ cat << EOF >> osc-kata-snp-runtimeclass.yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: kata-snp
handler: kata-snp
overhead:
  podFixed:
    sev-snp.amd.com/esids: 1
Scheduling:
  Node Selector:
    feature.node.kubernetes.io/amd-sev-snp: true
EOF

$ oc apply -f  osc-kata-snp-runtimeclass.yaml
```

### 5)	Verify creation of SNP CoCo  
* Use the `verification-pod.yaml` file (mentioned in the [attestation process section of OSC 1.7 document](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.7/html/user_guide/deploying-on-azure#verifying-attestation-process_azure-cc)) with slight change. Modify this file to change the value of `runtimeClassName` to `kata-snp` and remove annotations.

* Create the pod.
```
$ oc create -f verification-pod.yaml
```

* Access the pod and use dmesg to verify the SNP CoCo.
```
$ oc exec -it ocp-cc-pod -- bash
# dmesg | grep -i -e sev -e snp
[    0.050945] Memory Encryption Features active: AMD SEV SEV-ES SEV-SNP
[    0.163345] SEV: APIC: wakeup_secondary_cpu() replaced with wakeup_cpu_via_vmgexit()
[    0.168487] SEV: Using SNP CPUID table, 29 entries present.
[    0.221696] SEV: SNP guest platform device initialized.
[    1.291138] sev-guest sev-guest: Initialized SEV guest driver (using vmpck_id 0)
# exit
```
* One could verify the use of esids by SNP CoCo
```
$ oc describe node <nodename>
...
Annotations:
...
                    nfd.node.kubernetes.io/extended-resources: sev-snp.amd.com/esids
...
Capacity:
...
  sev-snp.amd.com/esids:  9
Allocatable:
...
  sev-snp.amd.com/esids:  9
Allocated resources:
...
  sev-snp.amd.com/esids  1             0
...
```
### 6)	Install Confidential Compute Attestation (Trustee) Operator for SNP attestation
Access the node using ssh and do the following.

#### 1. Install the trustee operator
```
$ cd coco-install/misc/trustee-operator-install
$ ./install.sh
```
It does the following.
  * Apply the operator manifests for namespace, operator group, catalog, subscription etc.
  * Create Trustee artifacts 

Check for operator controller manager and trustee deployment pods in the trustee-operator-system namespace.
```
$ oc get pods -n trustee-operator-system
```

#### 2.	Update the trustee image with the image which includes the [patch](https://github.com/cclaudio/trustee/tree/vcek-fetch-0.10.1) to download vcek certificates needed during SNP attestation.
```
$ oc set image -n trustee-operator-system deployment/trustee-deployment kbs=quay.io/niteesh/kbs-snp-vcek:v0.10.1
$ oc -n trustee-operator-system describe deployment/trustee-deployment | grep -i image
    Image:           quay.io/niteesh/kbs-snp-vcek:v0.10.1
```
The above method updates the image temporarily. To update the image permanently, one could modify the value of KBS_IMAGE_NAME by editing the csv of trustee-operator-system as follows.
```
$ oc get csv -n trustee-operator-system
NAME                      DISPLAY                            VERSION   REPLACES   PHASE
trustee-operator.v0.1.0   confidential compute attestation   0.1.0                Succeeded

$ oc edit csv -n trustee-operator-system trustee-operator.v0.1.0
$ oc -n trustee-operator-system describe deployment/trustee-deployment | grep -i image
    Image:           quay.io/niteesh/kbs-snp-vcek:v0.10.1
```
**Note:** The [patch](https://github.com/cclaudio/trustee/tree/vcek-fetch-0.10.1) downloads VCEK only for AMD Milan processors and therefore the attestation will work only for the nodes with AMD Milan processors.

#### 3. Get the IP address of kbs-service
```
$ oc get svc -n trustee-operator-system kbs-service -o jsonpath={.spec.clusterIP}
```


### 7)	Update Kata SNP configuration to use the Trustee for SNP attestation
```
$ sudo mount -o remount,rw /usr
$ sudo vi /usr/kata/share/defaults/kata-containers/configuration-qemu-snp.toml
...
kernel_params = "agent.aa_kbc_params=cc_kbc::http://<kbs-service-ip>:8080"
...
```

### 8)	Verify the SNP attestation  
* Recreate the pod using the above `verification-pod.yaml`.
```
$ oc create -f verification-pod.yaml
```

* Access the pod and fetch the secret from the pod.
```
$ oc exec -it ocp-cc-pod -- bash
# curl http://127.0.0.1:8006/cdh/resource/default/kbsres1/key1
```
It should return the secret (i.e. res1val1).