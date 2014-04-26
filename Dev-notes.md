Random useful notes for developing quil itself.

## How to update quil when new version of Processing is released
Unfortunately Processing doesn't use maven so we can't just update versions in `project.clj` and we have to upload Processing jars to clojars ourselves. 
### Uploading Processing jars

1 - Download new version of Processing, let it be `1.2.3`.  
2 - Create temp folder and copy 3 Processing jars there: 
  * `core/library/core.jar` -> `temp/processing-core-1.2.3.jar`
  * `modes/java/libraries/pdf/library/pdf.jar` -> `temp/processing-pdf-1.2.3.jar`
  * `modes/java/libraries/dfx/library/dxf/jar` -> `temp/processing-dfx-1.2.3.jar` 
 
3 - Create `temp/pom.xml` like this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>quil</groupId>
  <artifactId>processing-core</artifactId>
  <packaging>jar</packaging>
  <version>1.2.3</version>

  <licenses>
    <license>
      <name>GNU Lesser General Public License</name>
      <url>https://www.gnu.org/licenses/lgpl.html</url>
    </license>
  </licenses>
</project>
```
Check that `<version>1.2.3</version>` is correct version of Processing.  
4 - Upload all jars one by one to clojars using following command:
```shell
scp pom.xml processing-core-1.2.3.jar clojars@clojars.org:
```
Be sure you modified `<artifactId>` entry in `pom.xml` before uploading `pdf.jar` and `dxf.jar`.
More on pushing manually to clojars: https://github.com/ato/clojars-web/wiki/Pushing#ssh  
5 - Check if jars were uploaded successfully:
http://clojars.org/quil/processing-core
http://clojars.org/quil/processing-pdf
http://clojars.org/quil/processing-dfx  
6 - Modify `project.clj` to use new jars:
```clojure
:dependencies [...
               [quil/processing-core "1.2.3"]
               [quil/processing-pdf "1.2.3"]
               [quil/processing-dxf "1.2.3"]
               ...]
```
7 - Finally have fun fixing issues caused by new version!


