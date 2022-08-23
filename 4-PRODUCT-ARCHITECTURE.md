# 4. PRODUCT ARCHITECTURE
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
|Spatial | √ | X | X|
|Data | √ | X | X|
|Material | √| X | X|

|Subsystem 2 | Subsystem 1 | Subsystem 3 | Subsystem 4|
|------------|-------------|-------------|------------|
|Spatial | √| √ | X|
|Data | √ | X | X|
|Material | √ | X | X|

|Subsystem 3 | Subsystem 1 | Subsystem 2 | Subsystem 4|
|------------| ------------|-------------|------------|
|Spatial | No | √ | √|
|Data | X | √ | X|
|Material | X | √ | √|

|Subsystem 4 | Subsystem 1 | Subsystem 2 | Subsystem 3|
|------------|-------------|-------------|------------|
|Spatial | X| X | √|
|Data | X | √ | √|
|Material | X | X | √|



</body>

</html>


