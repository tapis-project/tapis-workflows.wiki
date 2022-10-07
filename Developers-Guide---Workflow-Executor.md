# Workflow Executor Service components (highest to lowest level)
## Application
This is the main class and entry point of the Workflow Executor Service. When this class is instantiated and called via the __call__ method, a connection to the message broker is established(RabbitMQ) and the workers are generated. When a message is received, the _on_message_callback function is invoked and a new thread is created in which workflow pre-processing, workflow execution, and cleanup will take place. 


## Step-by-step walkthrough of a WorkflowExecutor Worker execution

0. Message received & _on_message_callback triggered
1. Application checks out a WorkflowExecutor Worker from the WorkerPool 
2...

