# Capstone Final — MindDial AI

**ITAI 2277 | Fall 2026 | Final presentation: December 10, 2026**

## Project access

- [Live application](https://mind-dial.netlify.app/)
- [Public team source repository](https://github.com/Eraines12/Meom_Proxy_Clock_Project)
- [Download source ZIP](https://github.com/Eraines12/Meom_Proxy_Clock_Project/archive/refs/heads/main.zip)

## Install and run the public interface

```bash
git clone https://github.com/Eraines12/Meom_Proxy_Clock_Project.git
cd Meom_Proxy_Clock_Project
cd app
python -m http.server 8080
```
Open http://localhost:8080. This static interface can be tested without the private model. Use synthetic drawings only.

## Full inference and testing

See [backend installation instructions](https://github.com/Eraines12/Meom_Proxy_Clock_Project/blob/main/backend/README.md). Full scoring requires authorized access to the trained model and configured backend; the public repo alone does not guarantee full inference. From the cloned repository root, follow the backend setup documentation, then run the documented tests:

```bash
python -m pip install -r backend/requirements-test.txt
python -m pytest backend -q
node --test app/analysis.test.cjs netlify/tests/inference.test.mjs
```

These commands are documented by the team; tests have not been rerun for this portfolio. Missing backend configuration must produce no score.

## Final presentation

Upload the final PowerPoint and PDF to this folder. The presentation covers the goal, process flow, technology stack, demonstration, model, evaluation, code walkthrough and installation.

MindDial AI is an educational research prototype, not a diagnostic system. No restricted participant data or model artifacts are redistributed here.
