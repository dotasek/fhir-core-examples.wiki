The first step in validating a resource programatically is to initialize the ValidationEngine.

You can see how this is done by following the code in [this example](../tree/main/src/main/java/org/hl7/fhir/examples/validation/ValidationEngineInitialization.java), which loads the same IGs and extensions as the FHIR Validator would when no additional params are used (see [Running the Validator](https://confluence.hl7.org/display/FHIR/Using+the+FHIR+Validator#UsingtheFHIRValidator-Runningthevalidator)). These IGs and extensions will be referred to as default IGs and extensions below. Other initializations of the ValidationEngine are possible, but are outside of the scope of this example.

There are several parts to this initialization:

1. **Instantiating the ValidationEngine object**. You will need to specify the version of FHIR you intend to use, as well as a source for the FHIR specification.
2. **Setting the terminology server**. The terminology server will be used to validate any terminology contained in the resources to be validated. Validator CLI uses `http://tx.fhir.org` as its default server.
3. **Loading R5 extensions**. Version R5 is the base version of FHIR used for validation, and requires a number of default extensions to be loaded in order to work correctly. These are managed using the dedicated [R5ExtensionsLoader](https://github.com/hapifhir/org.hl7.fhir.core/blob/master/org.hl7.fhir.r5/src/main/java/org/hl7/fhir/r5/conformance/R5ExtensionsLoader.java).
4. **Instantiating an IG loader and loading necessary IGs**. The Validator can load multiple IGs for use in validation using the [IGLoader](https://github.com/hapifhir/org.hl7.fhir.core/blob/master/org.hl7.fhir.validation/src/main/java/org/hl7/fhir/validation/IgLoader.java). One default IG, `hl7.terminology` is required in order to work correctly. All other IGs desired for validations should be added after this. See [Validating against an Implementation Guide](https://confluence.hl7.org/display/FHIR/Using+the+FHIR+Validator#UsingtheFHIRValidator-Validatingagainstanimplementationguide).

Once the ValidationEngine is instantiated, you can validate resources using it by following the steps in [Validating Resources](FIXME)

