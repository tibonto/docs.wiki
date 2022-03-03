The visiting page or landing page of a registered ontology is a webpage that makes the ontology accessible for its audience. In the TIB's ontology registry, this is an instance of [VoCol](https://vocol.iais.fraunhofer.de/) software.
1. The URL for the visiting page would be `https://ontology.tib.eu/<projectID>` without the tailing "onto", for example in the clarify-onto, it would be the "clarify" word.
2. SSH to the server that runs the VoCol containers
3. Run `docker ps` command to list all the running containers.
4. Of those containers that are based on tib/vocol image, enumerate the internal port numbers assigned to them and chose another port that is not already in use. It is recommended to choose the port numbers in increments, so if the highest port number is 8130, choose 8131.
5. Issue this command: `docker run --name <projectID>OntoVocol  --restart=always -d -p 8131:3000 tib/vocol `.
6. Issue this command: `docker network connect ontologyNetwork <projectID>OntoVocol`.
7. Issue this command to log into the NginX container: `docker exec -it ontologyReverseProxy /bin/sh`.
8. Then `cd /etc/nginx/proxy.d`.
9. Open the NginX config file for editing using `nano proxy.conf`
10. Add a location to the end of the locations in the config file: `location /<projectID> {
        proxy_pass http://<projectID>OntoVocol:3000/;
    }`. pay attention to the tailing slashes.
11. Issue `nginx -s reload` to reload the config.
12. The web interface of the VoCol instance should be available at the URL of step 1.
13. Browse to that URL and configure the system to point to your ontology that has been created in the [Create a Project](https://github.com/tibonto/docs/wiki/Create-a-project) activity.
