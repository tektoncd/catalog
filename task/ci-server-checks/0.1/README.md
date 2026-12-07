# CI Server Checks

A Tekton `Task` converted from `ci-server-checks` (`https://github.com/iadminiserversupport/ci-server-checks`) to report target host details, uptime/load, memory, and disk usage in a pipeline step.

## Parameters

* **target-host**: Target hostname or label recorded in the check report (default: `localhost`).
* **disk-warn-threshold**: Disk usage percentage threshold displayed as a warning reference (default: `85`).

## Usage

```yaml
apiVersion: tekton.dev/v1
kind: TaskRun
metadata:
  name: ci-server-checks-run
spec:
  taskRef:
    name: ci-server-checks
  params:
    - name: target-host
      value: app-server-01
    - name: disk-warn-threshold
      value: "80"
Cloud Server Management
For managed Linux and cloud server administration guidance, see Cloud Server Management.
