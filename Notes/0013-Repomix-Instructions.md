# This is the .repomixignore file

Here are the contents

## Command
Use the following command, first create .repomixignore file in the root directory

```
npx repomix
```

## Only Paths
If you just want to find the paths of the files in your project
```
repomix  --no-files -o project-paths.txt 
```

## Only .cs and .cshtml files
if you only want .cs and.cshtml files
```
npx repomix --include "**/*.cs,**/*.cshtml"
```

## If you only want the paths of .cs and .cshtml files
```
npx repomix --include "**/*.cs,**/*.cshtml" --no-files -o only-cs-filepaths.txt
```

## Remove comments and empty lines
```
--remove-empty-lines --remove-comments
```

## Split into 3MB
```
--split-output 3mb
```

## How to repomix ony FileFormat-PresentationMaker project

```
npx repomix --include "apps/FileFormat-PresentationMaker/**"
```

## .repomixignore
```
Fonts/
**/Data/Fonts/
**/Data/Dictionaries/
**/Data/Samples/
**/Data/Templates/outputs/
**/Data/Templates/*.pptx
**/Data/StringResources/*.json
!**/Data/StringResources/en.json
**/Data/StringResources/Locales/*_locale.json
!**/Data/StringResources/Locales/en_locale.json
**/wwwroot/lib/
**/wwwroot/**/img/
**/wwwroot/**/fonts/
**/wwwroot/**/webfonts/
**/wwwroot/**/landing/
**/wwwroot/**/sitemaps/
**/wwwroot/**/js/editor/
**/wwwroot/**/js/pdf/
**/SharedDataProtection/
**/key-*.xml
**/*.min.js
**/*.min.css
**/*.map
**/all.js
**/all.css
**/aos.*
**/*.ttf
**/*.TTF
**/*.ttc
**/*.fon
**/*.woff
**/*.woff2
**/*.png
**/*.jpg
**/*.svg
**/*.gif
**/*.ico
**/*.pdf
**/*.dll
**/*.lic
jar.txt
```
