# OpenAPI-specifikation för RTF manuell komplettering BFF

Beskriver API:t mellan `rimfrost-regel-rtf-manuell-komplettering-fe` och `rimfrost-regel-rtf-manuell-komplettering-bff`.

- BFF:en ska implementera det genererade interfacet från `rimfrost-regel-rtf-manuell-komplettering-bff-openapi-jaxrs-spec` (Maven).
- Ett GitHub-workflow i detta repo ska generera TypeScript-typer från `openapi.yaml` till en artefakt som FE:n använder, när API:t ändras.
