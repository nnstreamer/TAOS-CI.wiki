Welcome to the TAOS-CI wiki!


## Release Note
 * https://github.com/nnsuite/TAOS-CI/wiki/Release-Note

The picture below shows how the continuous integration and deployment are related to each inspection process before merging the pull request into a mainline branch (e.g., Master) finally.
 * Red rectangle: It means that an inspection process has to go back to a start point.
 * Green rectangle: It means that an inspection process can to go to a next step without a return process.
<img src=https://user-images.githubusercontent.com/82404/47061963-d170b600-d20e-11e8-886b-7dffd8f68134.png>


## CI Server
 * CI Bot ID for webhook API
   * github.com nnsuite-ci account: https://github.com/nnsuite-ci (by Sewon Oh)
   * github.com taos-ci account: https://github.com/taos-ci (email: invain@naver.com)
 * CI Web Server: (Sewon Oh has issued the below hostnames at http://freedns.afraid.org)
   * http://nnsuite.mooo.com
 * A tool to import a github issue and pull request from github enterprise to github.com: 
   * https://github.com/leemgs/github-issues-import-ng

## Demo (Youtube): Case study
* How to install TAOS-CI -  https://youtu.be/fukF50siIGM (3 minutes)
* How to use web interface - https://youtu.be/UdGO6wQXGf4 (3 minutes)
* How to write new plugin module - https://youtu.be/_FvMmvJSBq4 (3 minutes)
* How to submit a pull request on TAOS-CI - https://youtu.be/2L2Hiy1qIdA (4 minutes)



## How to re-trigger a pull request
Sometimes, contributors meet unexpected CI failure even though they submit correct PRs. In this case, please re-trigger CI checker by appending `@open sesame mm/dd hh:mm` of your PR title. 
* Example: [segmentation] update model & change IPC `- @open sesame 08/15 18:27`

## Supported plug-in modules
* [TAOS-CI Plug-in Modules](https://github.com/nnsuite/TAOS-CI/wiki/TAOS-CI-Plug-in-Modules)


## Reference
* https://developer.github.com/webhooks/