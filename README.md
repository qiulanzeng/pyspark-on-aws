# Apache Spark running on EMR (Elastic MapReduce) workspaces.

- AWS console -> EMR -> EMR Studio -> Studios -> Create Studio
- Studio settings -> Edit -> Studio name (set your studio name, eg. TF-IDF) -> Workspace settings -> Workspace name (set your workspace name, notebook name, it will attach itself to the EMR Serverless application) -> Create studio and launch workspace
- select kernel
- EMR Studio -> select the created studio -> Workspace storage (click) -> Upload -> Add files (subset-small.tsv)
- Write your codes.

- Remove resources.
  - EMR Services -> Manage applications -> select the Seerless_Interactive_App_[number] -> Stop appliation -> select the app again -> Actions (Delete) -> Delete permenently -> Delete applications.
  - EMR Studio -> Workspaces -> select the workspace (your notebook name) -> Actions (Delete)
  - EMR Studio -> Studios -> select sutdio name (eg. TF-IDF) -> Delte
