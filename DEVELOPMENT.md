# How we build

This guide covers how we design, test, and release software across Datum Cloud and Milo. It's background for larger contributions. For the steps to propose a change, start with [CONTRIBUTING.md](https://github.com/datum-cloud/.github/blob/main/CONTRIBUTING.md).

A repository's own development docs take precedence over this page.

## Design

Match the amount of design to the size and risk of the change. A discussion on the issue is often enough. Write a design document when a change does any of the following:

- Touches more than one component
- Introduces a new API, resource type, or external dependency
- Is hard to reverse once shipped

Get feedback on the design before you write code. We plan platform-wide work in the [enhancements](https://github.com/datum-cloud/enhancements) repository.

### When do I need an API?

Datum and Milo are built on the Kubernetes API model, so most new features are resources rather than endpoints. Work through these questions in order:

1. **Does a consumer ask for something and need it kept true over time?** Model it as a resource with a desired state and a status. Don't add an imperative endpoint for each step.
2. **Can the resource be stored and served with plain create, read, update, and delete?** Use a custom resource definition (CRD). This is the default.
3. **Is the result computed or fetched from another data store on each request, so it's never stored?** Only then build an aggregated API server. It costs more to run and change, so treat it as the exception.
4. **Does something have to keep reality matching the resource?** Add a controller.

Design the API for intent, not mechanism. If the implementation changed completely, consumers shouldn't have to change anything.

### API conventions

- Report status as conditions, each with `type`, `status`, `reason`, `message`, and `lastTransitionTime`.
- Report `observedGeneration`, so a consumer can tell whether its latest change was processed.
- Validate and default on the server, so every client behaves the same.
- Paginate large collections with a continue token, not an offset.
- Mark a new API version as alpha (`v1alpha1`). Moving to beta (`v1beta1`) is a deliberate commitment to a settled shape, with a conversion path for later breaking changes.
- Deprecate a field before you remove it, name its replacement, and keep it working for a stated number of releases.

## Test

| Test | Question it answers | Runs against | Where it lives |
| --- | --- | --- | --- |
| Unit | Does this function or reconciler do the right thing for this input? | In-memory fakes, no cluster | The service's repository |
| Integration | Does this service behave correctly against a real API server? | A local API server, such as envtest, or a local kind cluster | The service's repository, before merge |
| End-to-end | Did the deployment connect several services correctly? | A deployed environment | The repository that owns the deployment |

- **Prefer a fake over a real dependency in unit tests.** They should be fast enough to run on every push.
- **Test a service's API contract in its own repository, before merge.**
- **Keep end-to-end tests for what only a deployment can show.** We write these with [Chainsaw](https://kyverno.github.io/chainsaw/).
- **Skip a test only when the environment lacks something it needs,** such as a credential. If a test is flaky, fix it or delete it.
- **A failing check blocks the merge.**

## Release

Merging to the default branch doesn't put a change in production. Changes reach staging first. Production follows when we cut a version and update the deployment to use it, so there can be a gap between your pull request merging and the change going live. Shipped changes appear in the [changelog](https://www.datum.net/changelog).

For how our team runs production, see [change management](https://www.datum.net/handbook/build/change) and [production readiness](https://www.datum.net/handbook/build/production-readiness) in the public handbook.

## Tools we commonly use

| Area | Tools |
| --- | --- |
| APIs and controllers | Kubernetes API machinery, CRDs, aggregated API servers |
| Testing | Go tests, envtest, kind, Chainsaw |
| Deployment | Kustomize, Flux, Helm, Pulumi |
| Task running | Task (`Taskfile.yaml`) |
| Dependency updates | Renovate |
| Observability | OpenTelemetry, VictoriaMetrics, Alertmanager, Grafana |
