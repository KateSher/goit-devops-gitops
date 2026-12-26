# GitOps-репозиторій Django

Helm-чарт у `charts/django-app` описує бажаний стан застосунку. За гілкою `final-project` стежить Argo CD.

Тег образу (`image.tag` у `values.yaml`) оновлює Jenkins після кожної збірки. Код застосунку, `Jenkinsfile` і Terraform розміщено в [goit-devops-ci-cd](https://github.com/KateSher/goit-devops-ci-cd/tree/final-project).
