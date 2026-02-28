## 安装
`npm install -g openclaw@latest`

### 1、报错：
`npm error code 69`
`npm error An unknown git error occurred`
`npm error command git --no-replace-objects ls-remote ssh://git@github.com/whiskeysockets/libsignal-node.git`
`npm error You have not agreed to the Xcode license agreements, please run 'sudo xcodebuild -license' from within a Terminal window to review and agree to the Xcode license agreements.`
`npm notice`
`npm notice New minor version of npm available! 11.9.0 -> 11.11.0`
`npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.11.0`
`npm notice To update run: npm install -g npm@11.11.0`
`npm notice`  
原因：   
Mac 系统没有同意 Xcode 的许可协议  
解决：  
`sudo xcodebuild -license`
  
### 2、报错：  
npm error code 128
npm error An unknown git error occurred
npm error command git --no-replace-objects ls-remote ssh://git@github.com/whiskeysockets/libsignal-node.git
npm error git@github.com: Permission denied (publickey).
npm error fatal: Could not read from remote repository.
npm error
npm error Please make sure you have the correct access rights
npm error and the repository exists.  
原因：GitHub SSH 公钥权限问题，系统无法通过 SSH 方式访问libsignal-node这个仓库，导致 npm 安装依赖失败。  
解决：  
核心是生成并配置 GitHub 的 SSH 密钥，让你的 Mac 能通过 SSH 免密访问 GitHub 仓库。


### 3、报错：  
npm error code EACCES
npm error syscall mkdir
npm error path /usr/local/lib/node_modules/openclaw
npm error errno -13
npm error Error: EACCES: permission denied, mkdir '/usr/local/lib/node_modules/openclaw'
npm error     at async mkdir (node:internal/fs/promises:856:10)
npm error     at async /usr/local/lib/node_modules/npm/node_modules/@npmcli/arborist/lib/arborist/reify.js:572:20
npm error     at async Promise.allSettled (index 0)
npm error     at async #reifyPackages (/usr/local/lib/node_modules/npm/node_modules/@npmcli/arborist/lib/arborist/reify.js:309:11)
npm error     at async Arborist.reify (/usr/local/lib/node_modules/npm/node_modules/@npmcli/arborist/lib/arborist/reify.js:121:5)
npm error     at async Install.exec (/usr/local/lib/node_modules/npm/lib/commands/install.js:151:5)
npm error     at async Npm.exec (/usr/local/lib/node_modules/npm/lib/npm.js:208:9)
npm error     at async module.exports (/usr/local/lib/node_modules/npm/lib/cli/entry.js:67:5) {
npm error   errno: -13,
npm error   code: 'EACCES',
npm error   syscall: 'mkdir',
npm error   path: '/usr/local/lib/node_modules/openclaw'
npm error }
npm error
npm error The operation was rejected by your operating system.
npm error It is likely you do not have the permissions to access this file as the current user
npm error
npm error If you believe this might be a permissions issue, please double-check the
npm error permissions of the file and its containing directories, or try running
npm error the command again as root/Administrator.
  
原因：  
权限不足问题，系统禁止当前用户在 /usr/local/lib/node_modules/ 目录下创建文件夹，这是 Mac 系统的安全限制导致的  
解决：  

