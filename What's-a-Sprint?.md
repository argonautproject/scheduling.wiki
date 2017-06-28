We're running a series of "Sprints" with three goals:

1. Ensure we have a chance to battle-test our latest Argonaut "best practice" IGs
2. Help existing Argonaut implementers come up to speed
3. Provide an easy on-ramp for new Argonaut implementers

# Each Sprint follows a common format

### Sign up

If you're working on a EHR FHIR Server, please complete the "servers" tab in the Google [spreadsheet]. <!-- You'll also share details about how a developer can obtain **OAuth client credentials** (`client_id` for public apps, or a `client_id` and `client_secret` for confidential apps) as well as **user login credentials. The preferred approach is to direct users to a web page where they can complete self-service registration. (If absolutely necessary, you can ask developers to e-mail you directly.) --> For each Sprint you need to complete [progress table](#) to indicate your readiness to participate.

If you're working on a client, please complete the client tab in the Google [spreadsheet].  For each Sprint you need to complete [progress table](#) to indicate your readiness to participate.

### Work on your FHIR API implementation
Each Sprint defines a set of Argonaut Scheduling objectives. Rather than re-hashing all of the details, we'll simply point to the [Scheduling Guide](http://build.fhir.org/ig/argonautproject/scheduling/index.html) so you can see what's expected.

<!--
### Work on your OAuth implementation

While we won't break down the OAuth objectives sprint-by-sprint, the expectation is that servers will follow Argonaut's best-practice approach by implementing the OAuth2-based [SMART on FHIR authorization specification](http://docs.smarthealthit.org/authorization). To make this more approachable for new implementers, you can think about handling security in four parts:

1. **open server**. Before you get OAuth working, and even once you have an OAuth-secured server, it can be helpful to host sample data at a totally unprotected https endpoint. This facilitates testing, debugging, and exploration

2. **Standalone launch**. Following SMART's "standalone launch" flow means that the user (patient, or clinician) can begin by launching an app, and from there can engage in a "connect to my EHR" workflow. This approach is suitable for MU3 patient API access.

3. **EHR launch**. Following SMART's "EHR launch" flow means that the user (patient, or clinician) can begin from the EHR or potal, and launch an app from there, ensuring that the app learns the context about the surrounding EHR or portal environment. This approach is suitable for embedding 
apps in an EHR or portal.

4. **Single Sign-on**. Using the OAuth2-based OpenID Connect framework for single sign-on, your authorization server can "vouch for" a user's identity. This helps ensure that users don't need to create a new account, with new credentials, for every app they use. This approach to SSO can be used with either of SMART's launch flows.

---
-->

[spreadsheet]: https://docs.google.com/a/healthedatainc.com/spreadsheets/d/1rBTOZ99xcN7Oc-qaq5Ynp0pZpOtG5EOyBtnAehaqSVo/edit?usp=sharing