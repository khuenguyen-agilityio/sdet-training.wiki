# Serenity BDD issues

## Report does not have format

🧬 **The reasons**
- I think this issue come from your device, not your code. This is the conflict in dependencies and it doesn't generate bootstrap for your report

💊 **The solutions**
- Try to delete folder .cache and .m2 in the Users folder then run again
- If the first solution doesn't work, please copy [bootstrap](https://github.com/khuenguyen-agilityio/sdet-training/files/14903768/bootstrap-serenity.zip) of the report and paste them in target/site/serenity

## Test case run failed on firefox

🧬 **The reasons**
- Firefox is running slower than Chrome or Edge, so sometimes test case will run on firefox will be failed
- Some interactions on Chrome can not apply to firefox

💊 **The solutions**
- Create interval waiting time for interactions (the best duration is 500 miliseconds)
- You should debug and try to find the interactions for cross browers

## Apache POI can not read excel file
![image](https://github.com/khuenguyen-agilityio/sdet-training/assets/140588261/31c8126c-5bc0-4888-8e59-0d80bc472780)

🧬 **The reasons**
- The excel file has unexpected error that Apache POI can not read them

💊 **The solutions**
- With debug, please create debug before Apache POI read them, try to open it with excel application and save it
- If the first solution doesn't work, please think about working with CSV file and using BufferReader