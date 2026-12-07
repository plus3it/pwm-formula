# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This formula installs PWM, a password self-service web application, on RedHat-family Linux. It does not build PWM. It downloads `pwm18.war`, `PwmConfiguration.xml`, and `PwmConfiguration.xml.sha1` from the S3 bucket named in the pillar key `pwm:lookup:config_bucket`. The states are `pwm.iptables`, `pwm.hostname`, `pwm.install`, `pwm.configure`, `pwm.customize`, and `pwm.ost_integration`. The `pwm` state (`pwm/init.sls`) includes all of them. `pwm.install` sets up Tomcat and httpd. `pwm.configure` sets up Postfix with Amazon SES settings from `pwm:lookup:ses_servers_and_ports`, `ses_akid`, and `ses_secret_key`. `pwm.ost_integration` runs only when `pwm:lookup:enable_ost_integration` is set, and then uses `ost_url`, `ost_api_key`, `environment_name`, and `pwm_email`. CI tests only `pwm.hostname`, on AlmaLinux 8 and 9.

### Formula-specific files

- `files/`: templates and scripts that the states copy with `salt://files/<state>/...`, grouped by state name (`install`, `configure`, `customize`, `ost_integration`). `files/` sits at the repository root, not under `pwm/`.
- `files/install/rerunhostnamestate.sh`: runs `salt-call --local state.apply pwm.hostname`. `pwm.install` schedules it with `at`.
- `files/configure/pwmconfmgmt.sh` and `inotifypwmconfig.sh`: copy the PWM configuration back to S3 when it changes. `pwm.configure` schedules `inotifypwmconfig.sh` with `at`.
- `files/ost_integration/watchnewuser-api.sh`: a cron job reads the PWM log and runs `ostapi-newuserticket.php` for each new user.
- `tests/pillar/test-empty/`: holds `top.sls` and an empty `main.sls` (`{}`), so the test pillar has no data.

### Deviations from the salt-formula profile

- The formula has no `map.jinja`, `parameters/`, or `libmapstack.jinja`. States and templates read pillar with `salt.pillar.get('pwm:lookup:<key>')`.
