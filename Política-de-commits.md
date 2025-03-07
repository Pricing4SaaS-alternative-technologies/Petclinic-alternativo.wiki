Con respecto a la política de commits se respetará la estructura de conventional commits, de la forma:
  
  <type>[optional scope]: <description>
  [optional body]
  [optional footer(s)]

  Donde type puede ser:
  
  Para código:
  
  · `fix`: si se trata de correcciones sobre codigo ya realizado, este será el type por defecto para los commits relacionados a issues de bugs, este type puede ser usado durante el desarrollo de funcionalidades si se ha realizado una revisión o modificación de codigo ya existente, pero esta decisión es libre para cada desarrollador
  
  · `feat`: type por defecto para commits de desarrollo de caracteristicas, relacionado a la adición de codigo nuevo. Este type puede ser usado durante correciones de bugs si es necesario añadir nuevo codigo, pero esta decisión es libre para cada desarrollador
  
   · `refactor`: si se realiza alguna tarea de refactorización de código.
  
  Para documentación:
  
  · `docs`: type asociado a la creación y correccion de documentación, este type es exclusivo de la documentación y no puede aplicarse otro type para este tipo de tareas.
  
 El contenido de los commits debe intentar ser lo mas hermético posible, intentado respetar que todo el contenido de este se pueda corresponder con un solo type.