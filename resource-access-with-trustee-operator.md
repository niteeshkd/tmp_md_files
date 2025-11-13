### Analysing and Simplifying the resource access using Attestation Policy and RVPS values with Trustee Operator

#### 0) Asumption:
Trustee operator is installed using [install.sh](https://github.com/openshift/trustee-operator/blob/main/scripts/install-helpers/install.sh).


#### 1)	Verify that the KBS is running without any issue.

```
$ oc -n trustee-operator-system get pods
NAME                                                   READY   STATUS    RESTARTS   AGE
trustee-deployment-665c9d64f5-z5s7s                    1/1     Running   0          18h
trustee-operator-controller-manager-7b885677c6-m8dpb   1/1     Running   0          6d19h

$ kbs_pod_name=$(oc get pods -n trustee-operator-system | awk '/trustee-deployment/ {print $1}')

$ oc -n trustee-operator-system logs  ${kbs_pod_name} --follow
```


#### 2)	Add a secret resource to the Trustee.

```
$ oc create secret generic encryption-key -n trustee-operator-system --from-literal key=the-key

$ CR_NAME=$(oc get kbsconfig -n trustee-operator-system -o=jsonpath='{.items[0].metadata.name}')
$ oc patch KbsConfig -n trustee-operator-system $CR_NAME --type=json -p='[{"op":"add", "path":"/spec/kbsSecretResources/-", "value":"encryption-key"}]'
```
Ensure that the above `encryption-key` is added.
```
$ oc -n trustee-operator-system describe KbsConfig $CR_NAME
```

#### 3)	Launch a coco pod with annotation to retrieve the attestation token.

```
$ cat verification.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ocp-cc-pod
  labels:
    app: ocp-cc-pod
  annotations:
    io.katacontainers.config.hypervisor.kernel_params: "agent.guest_components_rest_api=all"
spec:
  runtimeClassName: kata-cc
  containers:
    - name: skr-openshift
      image: registry.access.redhat.com/ubi9/ubi:latest
      command:
        - sleep
        - "36000"
      securityContext:
        privileged: false
        seccompProfile:
          type: RuntimeDefault

$ oc apply -f ./verification.yaml

$ oc get pods
NAME         READY   STATUS    RESTARTS   AGE
ocp-cc-pod   1/1     Running   0          71s

```

#### 4)	Try to retrieve the secret and look into the KBS log.

```
$ oc exec -it ocp-cc-pod -- curl http://127.0.0.1:8006/cdh/resource/default/encryption-key/key
rpc status: Status { code: INTERNAL, message: "[CDH] [ERROR]: Get Resource failed", details: [], special_fields: SpecialFields { unknown_fields: UnknownFields { fields: None }, cached_size: CachedSize { size: 0 } } }

$ kbs_pod_name=$(oc get pods -n trustee-operator-system | awk '/trustee-deployment/ {print $1}')

$ oc -n trustee-operator-system logs  ${kbs_pod_name} --follow
...
[2025-05-28T16:05:00Z INFO  actix_web::middleware::logger] 10.128.0.119 "POST /kbs/v0/auth HTTP/1.1" 200 74 "-" "attestation-agent-kbs-client/0.1.0" 0.000262
[2025-05-28T16:05:01Z INFO  attestation_service] Snp Verifier/endorsement check passed.
[2025-05-28T16:05:01Z INFO  actix_web::middleware::logger] 10.128.0.119 "POST /kbs/v0/attest HTTP/1.1" 200 1990 "-" "attestation-agent-kbs-client/0.1.0" 0.973249
[2025-05-28T16:05:01Z ERROR kbs::error] PolicyDeny
...
```
**Notes:** 
* The info `Snp Verifier/endorsement check passed` in the above log indicates that the evidence has been evaluated successfully by the attestation service.
* The error `PolicyDeny` indicates that the policy to retrieve the secret resource is denied. So, we need to look into the resource policy along with the attestaion policy.

#### 5)	Look into the resource policy.
```
$ oc -n trustee-operator-system get configmap | grep -e NAME -e resource
NAME                       DATA   AGE
resource-policy            1      23m

$ oc -n trustee-operator-system get configmap resource-policy -o yaml > resource-policy.yaml

# Remove the status related entries in resource-policy.yaml.

$ cat resource-policy.yaml
apiVersion: v1
data:
  policy.rego: |
    package policy
    default allow = false
    allow {
      input["submods"]["cpu"]["ear.status"] != "contraindicated"
    }
kind: ConfigMap
metadata:
  name: resource-policy
  namespace: trustee-operator-system

```
**Notes:** 
* Since the default access of the resource is not allowed, the rego statement `input["submods"]["cpu"]["ear.status"] != "contraindicated"` in the above resource policy would have to be true to allow the resource access.
* Just to access the resource without using the attestation policy, one could allow the default resource access (i.e. `default allow = true` ) in the above resource policy and apply it (i.e. `oc apply -f resource-policy.yaml`).
* The value of `input["submods"]["cpu"]["ear.status"]` can be checked from the attestation token.

#### 7)	Look into the attestation token.
```
$ AA_TOKEN=$( oc exec -it ocp-cc-pod -- curl http://127.0.0.1:8006/aa/token?token_type=kbs )
$ echo $AA_TOKEN | jq ".token" | awk -F "." '{print $2}' | base64 -d | jq > aa-token.json
$ cat aa-token.json 
{
  "typ": "JWT",
  "alg": "ES256",
  "jwk": {
    "alg": "ES256",
    "kty": "EC",
    "crv": "P-256",
    "x": "UxYVVDn5bCzUd_qBVxTkK7ynKF8kTFw9rYMxaDGYs_g",
    "y": "-HTy3hp2uR-DVrUGUqjeu6nv54nv2D--azgymwdDHQw"
  }
}
{
  "eat_profile": "tag:github.com,2024:confidential-containers/Trustee",
  "iat": 1748545277,
  "ear.verifier-id": {
    "developer": "https://confidentialcontainers.org",
    "build": "attestation-service 0.1.0"
  },
  "submods": {
    "cpu": {
      "ear.status": "contraindicated",
      "ear.trustworthiness-vector": {
        "configuration": 36,
        "executables": 33,
        "hardware": 97
      },
      "ear.appraisal-policy-id": "default",
      "ear.veraison.annotated-evidence": {
        "init_data": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
        "init_data_claims": null,
        "report_data": "yIdjCNPwVAMupueRB+XG3wX+CahVgOreYx8MntOa05FYfuxXOepqgfS2XPxolr7gAAAAAAAAAAAAAAAAAAAAAA==",
        "runtime_data_claims": {
          "nonce": "7+KOfbHF/1/3AOAa2O2xew5dCtEZB6EllFEW+wWPfJA=",
          "tee-pubkey": {
            "alg": "ECDH-ES+A256KW",
            "crv": "P-256",
            "kty": "EC",
            "x": "PUn-8zAfkjTCyIGl5k3e7pB7BpkUfMIme3ER2HTKQho",
            "y": "_LnSxzhgYth6qPgqiZP_Cb2w_xOehe8kuavhQwsWzxc"
          }
        },
        "snp": {
          "measurement": "o7Sv2XD49DnFGBkNCUdNzQ+1X0KDZe8bxDOKgpU1aMLD7WjbQ2dupTH2uvewHZ88",
          "platform_smt_enabled": "1",
          "platform_tsme_enabled": "0",
          "policy_abi_major": "0",
          "policy_abi_minor": "0",
          "policy_debug_allowed": "0",
          "policy_migrate_ma": "0",
          "policy_single_socket": "0",
          "policy_smt_allowed": "1",
          "reported_tcb_bootloader": "4",
          "reported_tcb_microcode": "213",
          "reported_tcb_snp": "22",
          "reported_tcb_tee": "0"
        }
      }
    }
  },
  "exp": 1748545577
}
```
We can see that the value of `.submods.cpu."ear.status"` in the above attestation token (i.e `aa-token.json` ) is `contraindicated`. Therefore the access to retrieve the secret was denied and the KBS log reported `PolicyDeny`. 
```
# cat aa-token.json | jq '.submods.cpu."ear.status"'
"contraindicated"
```
We can also note that the value of `.submods.cpu."ear.status"` as `contraindicated` is because of the following values of `configuration`, `executables` and `hardware` in `.submods.cpu."ear.trustworthiness-vector"`.
```
# cat aa-token.json | jq '.submods.cpu."ear.trustworthiness-vector"'
{
  "configuration": 3,
  "executables": 33,
  "hardware": 97
}
```
Since the value of `.submods.cpu."ear.veraison.annotated-evidence"` in the above attestation token contains a section for `snp` which indicates the SNP guest, we would need to look into the attestation policy for SNP and the cause of the above values of `configuration`, `executables` and `hardware`.

#### 8)	Look into the attestation policy.
Before looking into the attestation policy for SNP, let us look into the evidence available with the attestation token.
```
# cat aa-token.json | jq '.submods.cpu."ear.veraison.annotated-evidence".snp'
{
  "measurement": "o7Sv2XD49DnFGBkNCUdNzQ+1X0KDZe8bxDOKgpU1aMLD7WjbQ2dupTH2uvewHZ88",
  "platform_smt_enabled": "1",
  "platform_tsme_enabled": "0",
  "policy_abi_major": "0",
  "policy_abi_minor": "0",
  "policy_debug_allowed": "0",
  "policy_migrate_ma": "0",
  "policy_single_socket": "0",
  "policy_smt_allowed": "1",
  "reported_tcb_bootloader": "4",
  "reported_tcb_microcode": "213",
  "reported_tcb_snp": "22",
  "reported_tcb_tee": "0"
}
``` 
Now, look into the attestation policy.
```
$  oc -n trustee-operator-system exec -it ${kbs_pod_name} -- cat /opt/confidential-containers/attestation-service/policies/opa/default.rego | grep -v "#" | grep -v '^[[:space:]]*$' > attestation-policy.rego

$ cat attestation-policy.rego
package policy
import rego.v1
default executables := 33
default hardware := 97
default configuration := 36
executables := 3 if {
        input.sample.launch_digest in data.reference.launch_digest
}
hardware := 2 if {
        input.sample.svn in data.reference.svn
}
executables := 3 if {
        input.snp.launch_measurement in data.reference.snp_launch_measurement
}
hardware := 2 if {
        input.snp.reported_tcb_bootloader in data.reference.snp_bootloader
        input.snp.reported_tcb_microcode in data.reference.snp_microcode
        input.snp.reported_tcb_snp in data.reference.snp_snp_svn
        input.snp.reported_tcb_tee in data.reference.snp_tee_svn
}
configuration := 2 if {
        input.snp.policy_debug_allowed == 0
        input.snp.policy_migrate_ma == 0
        input.snp.platform_smt_enabled in data.reference.snp_smt_enabled
        input.snp.platform_tsme_enabled in data.reference.snp_tsme_enabled
        input.snp.policy_abi_major in data.reference.snp_guest_abi_major
        input.snp.policy_abi_minor in data.reference.snp_guest_abi_minor
        input.snp.policy_single_socket in data.reference.snp_single_socket
        input.snp.policy_smt_allowed in data.reference.snp_smt_allowed
}
else := 3 if {
        input.snp.policy_debug_allowed == 0
        input.snp.policy_migrate_ma == 0
}
executables := 3 if {
        input.tdx.quote.body.rtmr_1 in data.reference.rtmr_1
        input.tdx.quote.body.rtmr_2 in data.reference.rtmr_2
}
hardware := 2 if {
        input.tdx.quote.header.tee_type == "81000000"
        input.tdx.quote.header.vendor_id == "939a7233f79c4ca9940a0db3957f0607"
        input.tdx.quote.body.mr_seam in data.reference.mr_seam
        input.tdx.quote.body.tcb_svn in data.reference.tcb_svn
        input.tdx.quote.body.mr_td in data.reference.mr_td
}
configuration := 2 if {
        input.tdx.td_attributes.debug == false
        input.tdx.quote.body.xfam in data.reference.xfam
}
```
We can see that various values of the SNP guest evidence in the attestation token are being used with `input.snp.` in the above attestation policy. Various values with `data.reference.` in the above attestation policy will be obtained from rvps (i.e. Reference Value Provider Service) values.

Looking at the reported values of `executables`, `hardware` and `configuration` (i.e. `33`, `97`, `36` respectively ) in the attestation token and the above attestation policy, we can say that the right rvps values are not provided. So, to allow `executables`, `hardware` and `configuration` have the values of `3`, `2` and `2` respectively, we could either use hardcoded values instead of using `data.reference.*` or use `data.reference.*` and provide corresponding rvps values.

#### 9) Provide rvps values
Check existing rvps values.
```
$ oc -n trustee-operator-system get configmap | grep -e NAME -e rvps
NAME                       DATA   AGE
rvps-reference-values      1      29h

$ oc -n trustee-operator-system get configmap rvps-reference-values -o yaml > rvps-values.yaml

# After removing the status related entries in rvps-values.yaml
$ cat rvps-values.yaml
apiVersion: v1
data:
  reference-values.json: "[ \n]\n"
kind: ConfigMap
metadata:
  name: rvps-reference-values
  namespace: trustee-operator-system

```
Using various values with `.submods.cpu."ear.veraison.annotated-evidence".snp` in the attestation token (i.e. `aa-token.json`) and the required values with `data.reference.` for SNP in the attestation policy (i.e. `attestation-policy.rego`), one could update the rvps values as follows. One could also look into examples of rvps values for various attestation policies under [trustee-policies](https://github.com/confidential-devhub/trustee-policies).

```
$ cat aa_token.json | jq '.submods.cpu."ear.veraison.annotated-evidence".snp'
null
{
  "measurement": "o7Sv2XD49DnFGBkNCUdNzQ+1X0KDZe8bxDOKgpU1aMLD7WjbQ2dupTH2uvewHZ88",
  "platform_smt_enabled": "1",
  "platform_tsme_enabled": "0",
  "policy_abi_major": "0",
  "policy_abi_minor": "0",
  "policy_debug_allowed": "0",
  "policy_migrate_ma": "0",
  "policy_single_socket": "0",
  "policy_smt_allowed": "1",
  "reported_tcb_bootloader": "4",
  "reported_tcb_microcode": "213",
  "reported_tcb_snp": "22",
  "reported_tcb_tee": "0"
}

$ cat attestation-policy.rego| grep snp | grep 'data.' | awk -F 'reference.' '{print $2}'
snp_launch_measurement
snp_bootloader
snp_microcode
snp_snp_svn
snp_tee_svn
snp_smt_enabled
snp_tsme_enabled
snp_guest_abi_major
snp_guest_abi_minor
snp_single_socket
snp_smt_allowed

$ cat rvps-values.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: rvps-reference-values
  namespace: trustee-operator-system
data:
  reference-values.json: |
    [
     {
        "name": "snp_launch_measurement",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "o7Sv2XD49DnFGBkNCUdNzQ+1X0KDZe8bxDOKgpU1aMLD7WjbQ2dupTH2uvewHZ88"
          }
        ]
     },
     {
        "name": "snp_bootloader",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "4"
          }
        ]
     },
     {
        "name": "snp_microcode",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "213"
          }
        ]
     },
     {
        "name": "snp_snp_svn",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "22"
          }
        ]
     },
     {
        "name": "snp_tee_svn",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "0"
          }
        ]
     },
     {
        "name": "snp_smt_enabled",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "1"
          }
        ]
     },
     {
        "name": "snp_tsme_enabled",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "0"
          }
        ]
     },
     {
        "name": "snp_guest_abi_major",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "0"
          }
        ]
     },
     {
        "name": "snp_guest_abi_minor",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "0"
          }
        ]
     },
     {
        "name": "reference.snp_single_socket",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "0"
          }
        ]
     },
     {
        "name": "reference.snp_smt_allowed",
        "expiration": "2025-09-09T00:00:00Z",
        "hash-value": [
          {
                "alg": "sha256",
                "value": "1"
          }
        ]
     }
    ]

$ oc apply -f rvps-values.yaml

$ oc -n trustee-operator-system exec -it  ${kbs_pod_name} -- cat /opt/confidential-containers/rvps/reference-values/reference-values.json

```

#### 10) Update attestation policy (if needed)

Before updating the attestation policy, ensure that the attestation-policy configmap is enabled. If not enabled, add `kbsAttestationPolicyConfigMapName: attestation-policy` in KbsConfig as [suggested by Trustee Operator](https://github.com/openshift/trustee-operator/tree/main/scripts/install-helpers).

```
$ oc -n trustee-operator-system describe KbsConfig $CR_NAME | grep "attestation-policy"

$ oc -n trustee-operator-system edit KbsConfig $CR_NAME

$ oc -n trustee-operator-system describe KbsConfig $CR_NAME | grep "attestation-policy"
  Kbs Attestation Policy Config Map Name:  attestation-policy
```
Now, update the attestation policy.
```
$ cat attestation-policy.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: attestation-policy
  namespace: trustee-operator-system
data:
  default.rego: |
    package policy
    import rego.v1

    default executables := 33
    default hardware := 97
    default configuration := 36

    ##### SNP
    executables := 3 if {
      # In the future, we might calculate this measurement here various components
      input.snp.measurement in data.reference.snp_launch_measurement
    }

    hardware := 2 if {
      # Check the reported TCB to validate the ASP FW
      input.snp.reported_tcb_bootloader in data.reference.snp_bootloader
      input.snp.reported_tcb_microcode in data.reference.snp_microcode
      input.snp.reported_tcb_snp in data.reference.snp_snp_svn
      input.snp.reported_tcb_tee in data.reference.snp_tee_svn
    }

    # For the 'configuration' trust claim 2 stands for
    # "The configuration is a known and approved config."
    #
    # For this, we compare all the configuration fields.
    configuration := 2 if {
      input.snp.policy_debug_allowed == "0"
      input.snp.policy_migrate_ma == "0"
      input.snp.platform_smt_enabled in data.reference.snp_smt_enabled
      input.snp.platform_tsme_enabled in data.reference.snp_tsme_enabled
      input.snp.policy_abi_major in data.reference.snp_guest_abi_major
      input.snp.policy_abi_minor in data.reference.snp_guest_abi_minor
      input.snp.policy_single_socket in data.reference.snp_single_socket
      input.snp.policy_smt_allowed in data.reference.snp_smt_allowed
    }

    # For the `configuration` trust claim 3 stands for
    # "The configuration includes or exposes no known
    #  vulnerabilities."
    #
    # In this check, we do not specifically check every
    # configuration value, but we make sure that some key
    # configurations (like debug_allowed) are set correctly.
    else := 3 if {
      input.snp.policy_debug_allowed == "0"
      input.snp.policy_migrate_ma == "0"
    }

$ oc apply -f attestation-policy.yaml

$ oc -n trustee-operator-system get configmap | grep -e NAME -e attestation-policy
NAME                       DATA   AGE
attestation-policy         1      3m3s

```

#### 11) Retrieve the secret
Before retrieving the secret, get the value of `.submods.cpu."ear.status"` in the attestation token to ensure that its value is not `contraindicated`. If it is still `contraindicated`, look into the KBS log which might give some hints to correct the rvps values.
```
$ AA_TOKEN=$( oc exec -it ocp-cc-pod -- curl http://127.0.0.1:8006/aa/token?token_type=kbs )
$ echo $AA_TOKEN | jq ".token" | awk -F "." '{print $2}' | base64 -d | jq '.submods.cpu."ear.status"'
"affirming"
```

Now, verify retrieving the secret.
```
$ oc exec -it ocp-cc-pod -- curl http://127.0.0.1:8006/cdh/resource/default/encryption-key/key
the-key
```