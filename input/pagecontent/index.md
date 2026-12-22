### Test Data for the eHealth Infrastructure

The eHealth Infrastructure Test Data Implementation Guide is a FHIR Implementation Guide that defines test data resources for the Danish eHealth Infrastructure. Each test data resource is an instance of a profile published in the [eHealth Infrastructure Implementation Guide](http://ehealth.sundhed.dk/fhir). The eHealth Infrastructure Test Data Implementation Guide (this guide) defines no profiles, extensions, code systems or value sets of its own except for two control plane CodeSystem resources (see the description of the Loader below).

#### Test Data Structure

Test data covers 10 (test) patients with chronic obstructive pulmonary disease (COPD). Each patient is enrolled in episodes of care associated with a COPD condition for which a patient-specific COPD plan has been assigned for monitoring. The COPD monitoring plan schedules observations for oxygen saturation and pulse, and a symptoms questionnaire. The plan and submitted measurement data is monitored by a careteam (assigned to the plan), a care team with a single practitioner as participant.

Test Data are comprised of the following, overall categories:
* [Shared definitions](shared.md)
* [Patient data](patients.md) 

Organized by their [FHIR Composition Framework](https://www.hl7.org/fhir/R4/overview-arch.html#organizing) groupings the test data in the overall categories are:
* Shared Definitions
** Individuals - test patients and a test practitioner 
** Entities - organizations
** Care Provision - care teams (which the practitioner is member of)
** Definitional Artefacts - plan definitions describing activities, a questionnaire, and automated processing libraries
* Patient Data (for each test patient)
** Management - episode of cares
** Care Provision - care plans and service requests
** Diagnostics - observations and questionnaire responses
** Summary - conditions and clinical impressions
** Security - provenances
** Workflow - tasks

The test data in Shared Definitions are shared across vendor solutions and programmes while test data in Patient Data are labeled with a vendor specific coexistence tag. This way, a vendor's telemedicine solution/application can find "their" data in the eHealth Infrastructure, despite presence of other vendors/programmes. This way, use of coexistence tag for test data reflects the practice used already for all eHealth Infrastructure environments, including production.

#### Test Data Placeholders in Preparation for Use per Vendor

Test Data in the Patient Data category function as a template for which vendor specifi instances can be created. In preparation for this use, the test data contains placeholders as follows:
* Values written as `${...}` are substituted by the Loader (see below) at load time.
* *Environment values* — these belong to the deployment, not to the test data. Both take a code from a code system the core IG defines, and [Loader code systems](Bundle-loader-codesystems.md) carries a copy of each:
** `${EHEALTH_PROGRAM}` — the programme the care team works under. The plan and its activities do not carry it: a definition is not programme-specific. Codes: [eHealth Program](http://ehealth.sundhed.dk/fhir/CodeSystem-ehealth-program.html)
** `${COEXISTENCE_TAG}` — the coexistence tag in `meta.tag`, marking which deployment owns the record. Carried by the patient-specific resources only; the definitions do not have it. Codes: [eHealth System](http://ehealth.sundhed.dk/fhir/CodeSystem-ehealth-system.html)
* *Identifiers* — each under the naming system its resource type uses:
** `${CARETEAM_UUID}` — the care team the scenario runs under, written `urn:uuid:${CARETEAM_UUID}` under `urn:ietf:rfc:3986`, which has to be a full URI.
** `${PRACTITIONER_IDENTIFIER}` — the practitioner on that team, an LDAP uid.
** `${SUBMISSION_UUID}` — the identifier of an Observation or QuestionnaireResponse, a bare UUID under [eHealth Identifier](http://ehealth.sundhed.dk/fhir/NamingSystem-ehealth-identifier.html). **One value per resource, not one for all of them.** The identifier is normally assigned by the submit operation, but the loader derives a UUIDv5 from the resource and the coexistence tag it is being copied for, so the same input always produces the same identifier and loading twice creates nothing the second time.

The scenario carries a placeholder value for the coexistence tag and the corresponding ehealth program code, and the placeholders are substituted when the data is loaded on a specific environment. The vendor specific part of the scenario is duplicated across coexistence tag values when loaded.

#### Loading Test Data to an Environment using the Loader

* [Loader settings](Parameters-loader-settings.md), a plain `Parameters` resource carrying the anchor date the dates in the data are relative to.
* [Loader code systems](Bundle-loader-codesystems.md), a `Bundle` holding copies of the core IG's `ehealth-system` and `ehealth-program` CodeSystems, copied from the dependency IG. The loader checks the coexistence tags and programmes against them, and adds to terminology any code it lacks.

The example data is loaded on the development test environment (DEVENVCGI), after its clinical data has been cleared. Data already present is not created again, and the ClinicalImpressions and Tasks are created by triage rather than loaded. See [Loading](loading.html) for what a run removes, keeps and loads.



