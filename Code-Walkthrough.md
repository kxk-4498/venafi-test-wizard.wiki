
In this section, we will be going over key components of the Chaos Issuer. By the end of this walkthrough, you should have a good understanding of how the code works and be able to make modifications as needed.  

## `Venafi-test-wizard/api/v1alpha` ##

> This directory contains Custom Resource Definition(CRD) API Schema definitions for the self-signed-issuer v1alpha1 API group.

> `chaosissuer_types.go` contains the CRD API definition of the Chaos Issuer.

> `groupversions_info` contains the CRD API definition of certificate groups.

## `Venafi-test-wizard/application` ##

> This directory contains the configuration  yaml files of the test application. 
## `Venafi-test-wizard/config` ##
> This directory contains the configuration yaml files for different components.

## `Venafi-test-wizard/controllers` ##
> This directory contains the code for the Chaos Controller Manager.

> `certificaterequest_controller.go` is used to interact with incoming certificate requests from the cert-manager.

> `chaosissuer_controller.go` is used to interact with the Chaos Issuer and controls the certificate issuing process.

## `Venafi-test-wizard/issuer` ##
> This directory contains the code to generate a Self-Signed certificate.

> `signer/csr.go` generates the Certificate Signing Request.

> `signer/signer.go` signes the certificate and return it to the Chaos Issuer.

## `Venafi-test-wizard/cert-helper.sh` ##
> This file is a helper script to extract and add the certificate generate from Chaos Issuer to the Operation System's trusted certificate section.

## `Venafi-test-wizard/chaos_script.sh` ##
> This file contains the shell script for the Command Line Tool.