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