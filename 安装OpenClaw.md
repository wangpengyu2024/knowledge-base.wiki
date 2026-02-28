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
  
### 2、报错  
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

