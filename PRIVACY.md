# Locust on TOS privacy policy

The NAS administrator operates this self-hosted package and controls access, the scenario folder, container logs and backups.

## Processing and storage

Locust reads trusted Python scenario files from the read-only directory mounted at `/scenarios`, or uses a bundled local scenario. During a run, it processes the configured target address, request parameters and responses to calculate request counts, timing and failures. Custom scenarios determine whether requests carry credentials or personal data. The current statistics are held in memory. Docker logs can contain scenario names, target details, timestamps, errors and output written by the scripts. Report exports are stored by the user who downloads them.

## Sharing and external services

The bundled example sends HTTP requests to the Locust dashboard inside the same container after a user starts a run. A custom scenario sends the requests it defines to the target and any other services it calls, under the operator's control. The package does not configure third-party telemetry. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub for the package and image.

## Retention and data requests

The NAS administrator can edit or remove the source scenario files on the host, discard logs, and manage backups. Statistics are cleared when the container process is restarted. Holders of downloaded reports control their copies. Contact the NAS administrator for data access, correction or deletion and review TOS data options before uninstalling the package.

Restrict the dashboard and mount only scenarios appropriate for the people who operate it. Report package issues in this repository without submitting secrets or private test data.
