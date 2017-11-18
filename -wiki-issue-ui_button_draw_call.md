### UI button draw call 问题记录
================================
在unity hello world项目中, 新建了默认button, 生成prefab, 使用script 

```
Object obj = Resources.Load("Button");
for (int i = 0; i < 5; i++)  
{  
    GameObject buttonObject = (GameObject)Instantiate(obj, gameObject.transform);  
    UnityEngine.UI.Button button = buttonObject.GetComponent<UnityEngine.UI.Button>();  
}  
```
Instantiate 5 个button, 但是draw call 每个button都消耗2个

####

