# seedwing-keylime

To explore and evaluate the seedwing-policy towards adapting it as a policy engine for Keylime. 

In Keylime, a verifier receives  
1. an eventlog form the Keylime agent running on a TPM enabled node and 
2. a policy (with refstate) from the tenant interested in verification of the integrity of various software components (e.g. firmware, kernel, initrd, grug) involved in booting that node

and then verifies the refstate (i.e. expected states in terms of digests etc. of the various software components) by using a policy engine.

The policy engine is supposed to evaluate the policy (with refstate) against the eventlog and provide the result. If the evaluation fails, the policy engine needs to provide the cause of failure in terms of the components of the refstate for which the states do not match in the eventlog. 
