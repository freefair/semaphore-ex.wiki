<a id="repositories"></a>

A Repository is a place to store and manage Ansible content like playbooks and roles.

![Repositories list](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/repositories-list.webp)

The list shows the name, the Git URL with the branch, and the key used for authentication.

Semaphore understands Repositories that are:
  * a local file system (`/path/to/the/repo`)
  * a local Git repository (`file://`)
  * a remote Git Repository that is accessed over HTTPS (`https://`), SSH (`ssh://` or the short form `git@host:org/repo.git`)
  * `git://` protocol supported, but it is not recommended for security reasons.

All Task Templates require a Repository in order to run.

The playbook and directory picker uses a separate shallow checkout of the selected
branch to reduce download size. Task execution checkouts retain complete history;
this browsing optimization does not change task branch or commit selection.

## Shared checkout for large repositories

Enable **Single checkout for all templates** when keeping a separate copy of a large
Git repository for every template would consume too much disk space. The option is off
by default. The API field is `monorepo`.

Local filesystem paths do not use this option: the editor clears it when selecting
a local path, and the API stores and returns the option as false. Older backups
and execution snapshots receive the same normalization. A `file://` Git repository
is cloned and can use a shared checkout.

Templates using a shared checkout run on the branch configured on the repository.
They cannot set their own branch or enable task branch/commit overrides. Existing branch
settings from before the option was enabled are ignored while sharing is active.
The server also removes these inactive overrides and requested commits from jobs
sent to older runners that do not recognize the shared-checkout field.

Local tasks sharing the same checkout execute serially so another template cannot change
source files during a run. A local task awaiting manual confirmation retains this
lease, and waiting tasks occupy worker slots. Confirm or cancel that task to release
the checkout; use separate per-template checkouts when these waits must be independent. Container tasks keep the checkout protected while creating
their private bundle and then execute independently in isolated workspaces. Keep temporary
directories local to each HA node and runner; the option does not provide shared-filesystem
coordination between separate processes.

The checkout remains a working directory shared by these templates, so task scripts must
not leave generated files or local source edits there for another template to consume.
Ansible home directories for roles and collections remain separate per template.

Project backups and database-to-database imports preserve the option and any inactive legacy template branch settings.
See [the compatibility decision](ADR-0038-Monorepo-Compatibility).

<a id="authentication"></a>

## Authentication

If you are using a remote Repository that requires authentication, you will need to configure a key in the **Key Store** section of Semaphore.

For remote Repositories that use SSH, you will need to use your SSH key in the **Key Store**.

For Remote Repositories that do not have authentication, you can create a Key with the type of `None`.

Project [Host config](Host-Config) mappings select additional credentials for SSH hosts or Git URL prefixes, including dependencies hosted separately from the main repository.
Keep login/password values in the Key Store rather than writing them into repository URLs.
The Git client percent-encodes credentials when constructing HTTPS authentication URLs; repository events and task messages use redacted URLs.

### Bare-metal Git behind a proxy

The service's proxy environment does not automatically reach Git subprocesses.
List the required variable names in `forwarded_env_vars`, including `NO_PROXY` for internal destinations, or configure their values in `env_vars`.
For example, `forwarded_env_vars: [HTTP_PROXY, HTTPS_PROXY, NO_PROXY]` forwards those three variables from the service environment.
Include lowercase variants only when your environment uses them.
See [Configuration reference](Configuration-Reference).

## Repository browsing and recovery

Playbook browsing caches a checkout for each repository and requested branch.
Concurrent browse requests for the same checkout are serialized so an incomplete clone is not removed by a second browser request.
An interrupted clone without Git metadata is replaced by a fresh checkout; a failed pull can also trigger a fresh clone.
Keep server temporary directories local to each HA node.

When debug logging is enabled, repository operations include a repository prefix in the server log.
Repository and project-mapping credential values, including HTTP URL passwords and token-only userinfo, are redacted before command output is logged.
See [the compatibility contract](ADR-0034-HEC-and-Repository-Compatibility).

<a id="creating-a-new-repository"></a>

## Creating a New Repository

1. Make sure you have configured the key for the Repository you are about to add in the key store section.

2. Go to the Repositories section of Semaphore, click the **New Repository** button in the upper right hand corner.

3. Configure the Repository:
    * Name Repository
    * Add the URL. The URL must start with the following:
        * `/path/to/the/repo` for a local folder on the file system
        * `https://` for a remote Git Repository accessed over HTTPS
        * `ssh://` for a remote Git Repository accessed over SSH
        * `file://` for a local Git Repository
        * `git://` for a remote Git Repository accessed over Git protocol
    * Set the branch of the Repository, if you are not sure what it should be, it is probably master or main
    * Select the **Access Key** you configured prior to setting up this Repository.

4. Click Save once everything is configured.

When creating a repository through the API, use the same project ID in the URL and the request body. If you have permission to create repositories in the URL project but the body names a different project, Semaphore EX returns HTTP 400 without creating a repository in either project.

<a id="editing-an-existing-repository"></a>

## Editing an Existing Repository

1. Go to the Repositories section of Semaphore.

2. Click on the pencil icon next to the Repository you wish to change, then you will be presented with the Repository configuration.

<a id="deleting-a-repository"></a>

## Deleting a Repository

Make sure the Repository that is about to be delete is not in use by any Task Templates.
A Repository cannot be deleted if it is used in any Task Templates:
1. Go to the Repositories section of Semaphore.

2. Click on the trash can icon on of the Repository you wish to delete.

3. Click Yes on the confirmation pop-up if you are sure you want this Repository to be deleted.

<a id="requirements"></a>

## Requirements

During Ansible task preparation, Semaphore searches for role and collection requirements in the following locations. [Galaxy install options](Ansible#galaxy-requirements) control skipping, checksum reuse, and forced installation.

<a id="roles"></a>

### Roles

* `playbook_dir`/roles/requirements.yml
* `playbook_dir`/requirements.yml
* `repo_path`/roles/requirements.yml
* `repo_path`/requirements.yml

<a id="collection"></a>

### Collection

* `playbook_dir`/collections/requirements.yml
* `playbook_dir`/requirements.yml
* `repo_path`/collections/requirements.yml
* `repo_path`/requirements.yml

<a id="processing-logic"></a>

### Processing Logic

* Each file is processed independently
* If a file exists, it will be processed according to its type (role or collection)
* If any file processing results in an error, the installation process stops and returns the error
* The same requirements.yml file in the root directories (**`playbook_dir`/requirements.yml** and **`repo_path`/requirements.yml**) is processed twice - once for roles and once for collections

Semaphore will attempt to process all these locations regardless of whether previous locations were found or successfully processed, except in the case of errors.
