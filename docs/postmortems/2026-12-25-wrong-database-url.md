# Wrong database URL


**Postmortem date**: 25.12.2026
**Status**: Resolved


## Symptoms

The user could not find previously added entries into the Owners list, `KAFKA` was one of the entries mentioned.
Instead of the expected Owner list, users saw unfamiliar entries such as Betty Davis, suspecting that the data got reverted to some initial state.
Petclinic application works normally, no errors shown on the screen.


## Impact

While trying to add a visit, the user could not find the owner he had previously saved.
The Petclinic application remained operational, but users got data presented from the wrong database.
No original data was lost.

## Root Cause

On the EC2 instance where the Petclinic application is deployed, environment variable for `POSTGRES_URL` got changed via manual edit from `/petclinic` to `/postgres` inside `/opt/petclinic/compose.yml` file. When Docker Compose recreated the backend with changed configuration, Spring Boot connected to the wrong database. Connection was successful because `postgres` database exists on the volume mounted  to the database container inside the [Petclinic application compose file](/ansible/roles/petclinic/templates/compose.yml.j2).
Petclinic continued to work properly because `postgres` database got populated with [seed data and schema](/backend/src/main/resources/db/postgres/) automatically on the backend container restart. The [seed data](/backend/src/main/resources/db/postgres/data.sql) contains dummy entries for Petclinic sections including the Owners section, that is the reason why the user saw unfamiliar data entries. 

## Solution

Reran the Ansible [Petclinic playbook](/ansible/playbooks/deploy-petclinic.yml) so desired configuration got re-applied to the server.
Owner  which got entered by the user reappeared in the Owners list. 


## Improvements and actions

- Investigate why the Petclinic compose.yml file got modified directly on EC2 instance instead of through Ansible or CI/CD pipeline. 