## Task Registration

The following diagram describes the code sequence for registering (importing) a task into the ItemPoolAPI via the `/registerTask`-route.

```mermaid
---
config:
  look: classic
---
sequenceDiagram
  actor Client as Client
  participant TaskRegistrationRouter as TaskRegistrationRouter
  participant TaskRegistrationController as TaskRegistrationController
  participant TaskHandler as TaskHandler

  autonumber
  Client ->> TaskRegistrationRouter: POST /registerTask
  
  activate TaskRegistrationRouter
  TaskRegistrationRouter ->> TaskRegistrationController: register_task
  deactivate TaskRegistrationRouter

  activate TaskRegistrationController
  TaskRegistrationController ->> TaskRegistrationController: _select_task_handler
  TaskRegistrationController ->> TaskHandler: process_task
  deactivate TaskRegistrationController

  activate TaskHandler
  loop 
    TaskHandler -> TaskHandler: _register_materials
    
    alt 
        TaskHandler ->> TaskHandler: _handle_id
        TaskHandler ->> TaskMaterialRegistrationController: register_material
        deactivate TaskHandler
        
        activate TaskMaterialRegistrationController
        TaskMaterialRegistrationController ->> TaskMaterialRegistrationController: _select_material_handler
        TaskMaterialRegistrationController ->> TaskMaterialHandler: process_material
        deactivate TaskMaterialRegistrationController

        activate TaskMaterialHandler
        TaskMaterialHandler ->> TaskMaterialHandler: _select_metrics_handler
        TaskMaterialHandler ->> MetaDataInferenceHandler: infer_metadata
        deactivate TaskMaterialHandler

        activate MetaDataInferenceHandler
        MetaDataInferenceHandler -->> TaskMaterialHandler: {{metadata}}
        deactivate MetaDataInferenceHandler
    end
    
    TaskMaterialHandler -->> TaskMaterialRegistrationController: {{metadata}}
    TaskMaterialRegistrationController ->> DAO: store_task_material
    DAO -->> TaskMaterialRegistrationController: {{task_material_id}}
    TaskMaterialRegistrationController -->> TaskHandler: {{task_material_id}}
  end

  TaskHandler -->> TaskRegistrationController: {{task_material_id}}

  TaskRegistrationController ->> DAO: store_task
  DAO -->> TaskRegistrationController: {{TaskID}}

  TaskRegistrationController -->> TaskRegistrationRouter: {{TaskId}}

  TaskRegistrationRouter -->> Client: {{TaskID}}
```

### TaskRegistrationRequestObject
The general expected shape of the `TaskRegistrationRequestObject` is as follows:
```ts
{
    type: string;
    task: {
        task_stimulus: {
            [key: string]: any;
        }
        task_solutions: {
            [key: string]: any;
        }
    }
}
```

### SQLTaskRegistrationRequestObject
A more concrete example for one specific task would be the SQL-Task:
```ts
interface s {
    type: "sql";
    task: {
        task_stimulus: {
            instruction: [task_material_id | {
                text: string
                constraints?: {
                    [key: string]: any
                }
            }];
            problem_statement: [task_material_id | {
                text: string
                constraints?: {
                    [key: string]: any
                }
            }],
            db_schema: task_material_id | {
                schema: string,
                name: string
            },
            database: task_material_id | {
                database: string
                name: string
                dialect: "postgres" | "sqlite"
            }
        }
        task_solutions: {
            query: [{
                query: string,
                dialect: "postgres" | "sqlite",
                metadata?: {
                    [key: string]: any
                }
            }];
        }
    }
}
```

`task_material_id` refers to `task_materials` that were either registered with previous tasks or individually as its own `task_material` (see below). Referencing a `task_material_id` may substitute specifying all materials in a single request.

## Task Material Registration
`task_materials` can also be registered by themselves. This may be useful if a lot of tasks refer to a material. Then the material can be registered separately and while registering the tasks, only the reference-id to the material has to be provided.