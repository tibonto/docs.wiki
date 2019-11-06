This activity installs and sets up all the servers and accounts required to operate the registry.
1. Use [LDM](https://github.com/TIBHannover/ldm.base) for the registry system. It enables creating entry records for the designated ontologies.
2. DLM requires a predefined set of metadata attributes of the ontology, e.g., name, description, maintainer, source URL, visiting URL, and published version.
3. Pull the LDM repository and build a Docker image from it.
4. Deploy the Docker image to a machine under the registry’s URL.
5. Create an organization on GitHub and call it “tibonto”, if not already done.
6. Add this document as a set of wiki entries on the GitHub organization
