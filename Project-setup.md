- Navigate to your `build.gradle` file
- Add these code blocks:
```
repositories {
    maven {
        url = "https://www.cursemaven.com"
    }
}
```
and
```
dependencies {
    compile fg.deobf('curse.maven:configuration-444699:<fileID>')
}
```
- Refresh your gradle project
---

File IDs (can be found on curseforge when you click on specific file - it's visible in URL)
| Version | File ID |
| ------- | ------- |
| 1.12.2  | 3241921 |
| 1.14.4  | 3226029 |
| 1.15.2  | 3226030 |
| 1.16.5  | 3528605 |

## Additional notes
It's worth also downloading sources which contain documentation on methods and it will make your development much better.
Sources can be found under [Releases](https://github.com/Toma1O6/Configuration/releases)