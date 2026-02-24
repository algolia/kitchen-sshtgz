kitchen-sshtgz
==============

Improved file transfers for test-kitchen (especially EC2) using tgz archives and SSH.

Quick Start
-----------

Run `chef gem install kitchen-sshtgz` and then set your transport to `ssh_tgz`:

```
transport:
  name: ssh_tgz
```

Version compatibility
---------------------

Be carefull this gem version needs to be adapted depending on the test-kitchen gem version (actually depending on the chefdk / chef-workstation / cinc-workstation).

| test-kitchen | kitchen-sshtgz |
| ------------ | -------------- |
| ~> 2.0       | ~> 1.0         |
| ~> 3.0       | ~> 2.0         |


License
-------

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
