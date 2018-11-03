Welcome to the TAOS-CI wiki!

<img src=https://user-images.githubusercontent.com/82404/47061963-d170b600-d20e-11e8-886b-7dffd8f68134.png>

## Release Plan
 * https://github.com/nnsuite/TAOS-CI/wiki/Release-Plan

## CI Server
 * CI Bot ID for webhook API
   * nnstreamer repository: https://github.com/nnsuite-ci (by Sewon Oh)
   * TAOS-CI repostiroy: https://github.com/taos-ci (email: invain@naver.com)
 * CI Web Server: (Sewon Oh has issued the below hostnames at http://freedns.afraid.org)
   * http://nnsuite.mooo.com
   * http://taos-ci.mooo.com
 * A tool to import a github issue and pull request from github enterprise to github.com: 
   * https://github.com/leemgs/github-issues-import-ng

## Demo: Case study
* How to add new CI module, prohibited-words checker - https://youtu.be/_FvMmvJSBq4
* How to submit a pull request - https://youtu.be/QJATuClEkZE
* How to modify an existing CI module, cppcheck -  https://youtu.be/VmU6sre_kx0



## How to re-trigger a PR
Sometimes, contributors meet unexpected CI failure even though they submit correct PRs. In this case, please re-trigger CI checker by appending `@open sesame mm/dd hh:mm` of your PR title. 
* Example: [segmentation] update model & change IPC `- @open sesame 08/15 18:27`

## Plug-in modules
* [TAOS-CI Plug-in Modules](https://github.com/nnsuite/TAOS-CI/wiki/TAOS-CI-Plug-in-Modules)


## Reference
* https://developer.github.com/webhooks/