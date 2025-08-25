![Build Status](https://github.com/pabloanello/ci-cd-demo/actions/workflows/docker-ci.yml/badge.svg)

# CI/CD Pipeline Demo
A simple app with **Docker** and **GitHub Actions** for CI/CD.

## ✅ Build & Run
```bash
docker build -t ci-cd-demo .
docker run -p 5000:5000 ci-cd-demo

