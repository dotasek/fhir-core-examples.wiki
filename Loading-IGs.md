Implementation Guides or IGs are part of the FHIR validation process (see [Validating against an Implementation Guide](https://confluence.hl7.org/display/FHIR/Using+the+FHIR+Validator#UsingtheFHIRValidator-Validatingagainstanimplementationguide)). Multiple IGs can be used for validation.

You can see how this is done by following the code in [this example](../tree/main/src/main/java/org/hl7/fhir/examples/validation/LoadIGs.java)

There are two parts to adding an IG.

1. **Instantiating the [IGLoader](https://github.com/hapifhir/org.hl7.fhir.core/blob/master/org.hl7.fhir.validation/src/main/java/org/hl7/fhir/validation/IgLoader.java) class**. You only need to do this once and re-use the IGLoader instance for subsequent IGs.
2. **Loading the IG**. IGs are loaded by specifying a source, which can take a number of formats as described in [Loading an implementation Guide](https://confluence.hl7.org/display/FHIR/Using+the+FHIR+Validator#UsingtheFHIRValidator-LoadinganimplementationGuide). In this repository, IGs are loaded both by package name, and by an absolute path to a package file.


 