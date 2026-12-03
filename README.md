# CI/CD Final Project

This project builds a continuous integration and continuous delivery pipeline
for a Python counter microservice. GitHub Actions checks the source code with
flake8 and runs the unit tests with nose. The OpenShift pipeline uses Tekton
to test the application, build its container image, and deploy it.<img width="1919" height="963" alt="image" src="https://github.com/user-attachments/assets/3582d5f4-56e1-4717-b2bf-3579b28e3fd5" />
