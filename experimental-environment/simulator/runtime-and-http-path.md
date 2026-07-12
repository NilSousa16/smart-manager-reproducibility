# Simulator runtime and experimental communication path

## Python runtime

The simulator backend ran inside the project virtual environment:

    /home/labes2/repositories/wiser/m2smartsimulation/backend/venv/bin/python

Confirmed version:

    Python 3.10.12 (main, Mar 3 2026, 11:56:32) [GCC 11.4.0]

pip version:

    pip 22.0.2

The dependency list was generated with:

    pip freeze | sort > requirements-experiment.txt

The resulting dependency file is included as `requirements-experiment.txt`.

## HTTP client and endpoints

The backend used Python `requests` and invoked HTTP operations against the Smart Manager endpoints. Inspected calls included GET, POST, and PUT.

Observed characteristics:
- HTTP endpoints on port 8181
- endpoint context `/cxf`
- gateway registration/query endpoints
- device registration/query endpoints
- gateway-status endpoints
- device-status endpoints

## Experimental communication statement

The simulator-to-management-server path evaluated in the experiments used HTTP requests to endpoints exposed under `/cxf` on port 8181.

## Security/repository note

Do not commit the original `.env` containing a public IP address. Use the sanitized `endpoints.env.example`.
