# DEPLOY

1. Ensure to stay in the root of workspace/project you own which is  
   currently configured; not the location of this file; not a git repo.
2. Draft back an existing or create a new portable interactive html  
   map accompanied with `deployment-index.md` opened with the map's  
   state and pointing to the map file and every its deployed section.  
   Adhere:
   - write-lock while drafted or section editing by another context;
   - mark any multi-turn queries expected as to be scripted single-turn;
   - script once now and rebuild the index on every map change.
3. Script and remember the path in your context a private conductor  
   processing a durable deployment plan of visitor prompts as so:
   1. plan and strip `NEXT: <file>` if present;
   2. run visitor as a pair of enveloped prompts within two extra  
      clean workspace contexts `executor` and `checker`:
      - the executor is instructed to return a map section in its  
        current state to be appended to the map by the conductor; let
        it optionally return extra visitors to be inserted prior the  
        rest of the plan;
      - the checker is instructed to return a single check in form of  
        a durable path pointing at workspace uniquely named acceptance  
        script for that visitor to be appended to the successful  
        executor's returned section; accumulate checks from every  
        visit trial; limit to 3 trials max unless otherwise instructed;
      - the conductor runs them using the same model unless otherwise  
        instructed:
        1. wait both;
        2. run the accumulated checks from all the current visit trials;
        3. halt and report when check results are not consistent;
        4. stop the visit when all accumulated checks `FAIL` and  
           repeat with the check defects injected into the executor's  
           envelop;
        5. write the section to the map.
      - update the visitor in the plan and proceed to the next visitor.
4. Launch the implemented conductor in your context with this file's  
   `NEXT:` prompt as the only item in the plan; don't read ahead any  
   extra prompt files recursively or other old files in the workspace  
   that don't belong to your context.

NEXT: <TBD-ROOTS - ask a project.md>
