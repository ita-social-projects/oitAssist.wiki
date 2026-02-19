To add a new environment variable, need to do the following:
1. Adding a variable to repository secrets:
   - Settings tab -> Secrets and variables -> Actions -> New repository secret;
   - Set the name and Secret value -> Add secret;

2. Next step is, adding an environmental variable into GitHub actions file (**_.github/workflows/main.yml_**):
   - In action "deploy", step`s name "Deploy to Azure VM via SSH", set the new env (**_Example: DATASOURCE_URL: ${{secrets.DATASOURCE_URL}}_**). Where secrets.DATASOURCE_URL is the name of a new variable in GitHub secrets;
   - In the same step, also add this variable to the envs parameter (**_Example: ... , "name of the variable", ..._**)

3. The last step is, adding an environmental variable to docker-compose file (**_docker-compose.yml_**)
   - Backend container, in the section "environment", add a new variable (**_Example: DATASOURCE_URL: ${DATASOURCE_URL}_**)

   