# 4. PRODECT ARCHITECTURE
 ## 4.1 Subsystem List
|SI NO |Subsystem |
|------|----------|
|1|Detecting Unit|
|2|collecting Unit|
|3|Carring Unit|
|4|Placing Unit|
 ## 4.2 Interaction Details
|Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 4|
|------------| ----------- |------------ |------------|
|Spatial | Yes | No | No|
|Data | Yes | No | No|
|Material | Yes | No | No|

|Subsystem 2 | Subsystem 1 | Subsystem 3 | Subsystem 4|
|------------|-------------|-------------|------------|
|Spatial | Yes | Yes | No|
|Data | Yes | No | No|
|Material | Yes | No | No|

|Subsystem 3 | Subsystem 1 | Subsystem 2 | Subsystem 4|
|------------| ------------|-------------|------------|
|Spatial | No | Yes | Yes|
|Data | No | Yes | No|
|Material | No | Yes | Yes|

|Subsystem 4 | Subsystem 1 | Subsystem 2 | Subsystem 3|
|------------|-------------|-------------|------------|
|Spatial | No | No | Yes|
|Data | No | Yes | Yes|
|Material | No | No | Yes|



</body>

</html>


