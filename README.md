# Example Java GraphQL Provider

![Build](https://github.com/pactflow/example-provider-springboot/workflows/Build/badge.svg)

[![Can I deploy Status](https://testdemo.pactflow.io/pacticipants/pactflow-example-provider-java-graphql/branches/main/latest-version/can-i-deploy/to-environment/production/badge.svg)](https://testdemo.pactflow.io/overview/provider/pactflow-example-provider-java-graphql/consumer/pactflow-example-consumer-java-junit)

[![Pact Status](https://testdemo.pactflow.io/pacts/provider/pactflow-example-provider-java-graphql/consumer/pactflow-example-consumer-java-junit/latest/badge.svg)](https://testdemo.pactflow.io/pacts/provider/pactflow-example-provider-java-graphql/consumer/pactflow-example-consumer-java-junit/latest) (latest pact)

[![Pact Status](https://testdemo.pactflow.io/pacts/provider/pactflow-example-provider-java-graphql/consumer/pactflow-example-consumer-java-junit/latest/prod/badge.svg)](https://testdemo.pactflow.io/pacts/provider/pactflow-example-provider-java-graphql/consumer/pactflow-example-consumer-java-junit/latest/prod) (prod/prod pact)


This is an example of a Java Spring Boot GraphQL provider that uses Pact, [PactFlow](https://pactflow.io) and GitHub Actions to ensure that it is compatible with the expectations its consumers have of it.

The project uses a Makefile to simulate a very simple build pipeline with two stages - test and deploy.

Want to see what this example publishes? Browse the [read-only PactFlow demo workspace](https://testdemo.pactflow.io/login?code=88f7810e-c7dc-493b-9c3d-7849952f1d9a) (no sign-up needed) and look for the `pactflow-example-provider-java-graphql` application. Our CI publishes this example's contracts and verification results there.

Want to run it yourself? Fork this repository and create a [free PactFlow trial account](https://pactflow.io/try-for-free/). Then create a read/write API token in your workspace settings, add it to your fork as the `PACTFLOW_TOKEN_FOR_CI_CD_WORKSHOP` GitHub Actions secret, and in `.github/workflows/build.yml` and `.github/workflows/contract_requiring_verification_published.yml` set `PACT_BROKER_BASE_URL` to your workspace URL (e.g. `https://<your-account>.pactflow.io`) and `PACT_BROKER_HOST` to the same host without `https://` (e.g. `<your-account>.pactflow.io`).

## Project Phases

The project uses a Makefile to simulate a very simple build pipeline with two stages - test and deploy.

- Test
  - Run tests (including the pact tests that generate the contract)
  - Publish pacts, tagging the consumer version with the name of the current branch
  - Check if we are safe to deploy to prod (ie. has the pact content been successfully verified)
- Deploy (only from main)
  - Deploy app (just pretend for the purposes of this example!)
  - Tag the deployed consumer version as 'prod'

## Dependencies

- Docker
- A [PactFlow](https://pactflow.io) account
- A [read/write API Token](https://docs.pactflow.io/#configuring-your-api-token) from your PactFlow account
- Java 19+ installed
- A linux based environment (e.g. MacOSX, Linux, Windows Subsystem for Linux)

## Usage

See the [PactFlow CI/CD Workshop](https://github.com/pactflow/ci-cd-workshop).

The below commands are designed for a Linux/OSX environment, please translate for use on Windows/PowerShell as necessary:

Please ensure the following environment variables have been exported in the process that you run the tests (generally a terminal):

```
export PACT_BROKER_TOKEN=<your pactflow read/write token here>
export PACT_BROKER_BASE_URL=https://<your pactflow subdomain>.pactflow.io
export PACT_BROKER_HOST=<your pactflow subdomain>.pactflow.io
```

You can run the tests locally with:

```
make test
```

### Simulating CI

Usually, you would integrate this into a real CI system (such as Buildkite/Jenkins/CircleCI etc., or GitHub Actions as this repository is built against).

You can simulate a CI process with the following command:

```
make fake_ci
```

## Graphiql 

Once you start the app (`./gradlew bootRun`) you can view the Graphiql interface and interact with the GraphQL server at http://localhost:8080/graphiql


Example query:
```gql
{
  product(id: 1) {
    id
    name
    type
  }
}
```