## 1. How to login to national clouds

- In IntelliJ, there is a plugin setting to allow user switching between cloud easily.

   ![image](https://user-images.githubusercontent.com/49381248/136506775-44d2fba8-f514-47b8-b0a8-b2e237219cf8.png)

- In Eclipse, you need to:
   * Create a new file “AadProvider.json” under the following folder: `<userhome>\.AzureToolsForEclipse`

     ![image](https://user-images.githubusercontent.com/49381248/136506825-f78af114-1459-44cb-8cb1-85e7e949a990.png)

   * Add the following content into the file, you shall change `CHINA` to other cloud names eg: `GLOBAL`, `GERMAN`, `US_GOVERNMENT`:
        ```json
        {
            "EnvironmentName": "CHINA"
        }
        ```
   * Save the file and restart Eclipse

## 2. Caused by: java.io.IOException: Cannot run program "func",  error=2, No such file or directory

The root cause of this issue is described at https://depressiverobot.com/2016/02/05/intellij-path.html, the intellij idea is started with empty PATH so all the plugin written in Java will not be able to execute the command in path like 'func'. The solution is to run the following script on terminal and restart intellij:

```
curl https://gist.githubusercontent.com/depressiveRobot/9cb8f799c970f0cd57ea/raw/964253533dd46e0202c4873468b3a1ef304b0af1/osx-intellij-set-path.sh > osx-intellij-set-path.sh
chmod +x osx-intellij-set-path.sh
./osx-intellij-set-path.sh "/Applications/IntelliJ IDEA.app" "$PATH"
```

## 3. How to get the function core tools path
- Windows: Please execute `where func` in cmd
    * If you install function core tools with npm, you may get two result with `where func`, please use the result with `func.cmd` as the function core tools path in function run configuration.
    * If you install function core tools with chocolatey, you may not able to get the path with `where func`, please search the func in chocolate lib folder ([refer](https://chocolatey.org/courses/getting-started/installation-in-detail)) and set the result in function run configuration.
- Mac/Linux: Please execute `which func` in bash