喺`PowerShell`撳咗`npm install`但係出現以下信息：

```
npm : 因為這個系統上已停用指令碼執行，所以無法載入 C:\Program Files\nodejs\npm.ps1 檔案。如需詳細資訊，請參閱 about_Execution_Policies，網址為 https:/go.microso`
ft.com/fwlink/?LinkID=135170。
位於 線路:1 字元:1
+ npm install
+ ~~~
    + CategoryInfo          : SecurityError: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess
```

REF: [CC的技術隨筆 - VSCode 執行 npm install 失敗](https://akoncc.github.io/2019/11/01/vscode-cant-run-script/)

PowerShell 有四種執行規則：
* Restricted：所有 PowerShell Script(.ps1) 皆無法執行。(Windows系統預設)
* AllSigned：所有 `PowerShell Script` 都要有受信任嘅發行簽署先可執行
* RemoteSigned：從異地下載嘅 PowerShell Script 要有受信任嘅發行簽署先可執行，本機嘅 PowerShell Script 可直接執行
* Unrestricted：無限制，所有 PowerShell Script 皆可執行


打開 `PowerShell ISE`
執行 `get-executionpolicy` 睇下目前係用緊邊個規則。
如果係 `Restricted` 就用`set-executionpolicy remotesigned`改成 `RemoteSigned`


但係如果出現以下信息：
```
set-executionpolicy : 拒絕存取登錄機碼 'HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\PowerShell\1\ShellIds\Microsoft.PowerShell'。 若要變更預設 (LocalMachine) 領域的執行原則，請使用 [以系統管理員身分執行] 選項啟動 Windows PowerShell。若要變更目前使用者的執行原則，請執行 "Set-ExecutionPolicy -Scope CurrentUser"。
位於 線路:1 字元:1
+ set-executionpolicy remotesigned
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : PermissionDenied: (:) [Set-ExecutionPolicy], UnauthorizedAccessException
    + FullyQualifiedErrorId : System.UnauthorizedAccessException,Microsoft.PowerShell.Commands.SetExecutionPolicyCommand
```

就根據提示改成執行 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 或者以管理員身份打開`PowerShell ISE`

