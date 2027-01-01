# Total desktop releases

Download Total for Apple silicon Macs and Windows from [the Total website](https://irminflow.com/#download).

This repository hosts the approval workflow and published desktop packages. Total's application source, build credentials, and private signing keys stay in the private project.

For each candidate, the release team checks the version and SHA-256 fingerprint against the reviewed build before approving the production deployment. The fingerprint covers the source revision and all installer and updater files. An approval applies only to that exact set of files.

Publication uses the successful protected review for the same version, package fingerprint and workflow revision. The publication workflow checks the signature with a public verification key and matches all staged files against the reviewed fingerprint before making a draft available. No private repository access or signing credentials are required here.
