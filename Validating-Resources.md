Once a ValidationEngine is instantiated, and relevant IGs are loaded, resources can be validated.

You can see how this is done by following the code in [this example](../tree/main/src/main/java/org/hl7/fhir/examples/validation/ValidateAResource.java)

This particular example indicates a local file containing a resource should be validated. The validation will include whatever profiles the resource should be validated against.

Results for a validation are returned as [OperationOutcome](https://github.com/hapifhir/org.hl7.fhir.core/blob/master/org.hl7.fhir.r5/src/main/java/org/hl7/fhir/r5/model/OperationOutcome.java) objects. An OperationOutcome contains a list of OperationOutcomeIssueComponent objects, which contain information such as IssueSeverity and descriptions of the nature of Issues.