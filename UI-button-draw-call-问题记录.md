### UI button draw call 问题记录
********************************
#### 问题
在unity hello world项目中, 创建一个button(默认配置), 生成prefab, 使用script 

```
Object obj = Resources.Load("Button");
for (int i = 0; i < 5; i++)  
{  
    GameObject buttonObject = (GameObject)Instantiate(obj, gameObject.transform);  
    UnityEngine.UI.Button button = buttonObject.GetComponent<UnityEngine.UI.Button>();  
}  
```
Instantiate 5 个button, 但是**每个button都使用2个draw call**

#### 记录欢哥答疑:
1. button存在两个渲染材质, 一个button的底图, 一个button的文字.
1. 由于文字和底图重叠在一起, 而unity是按照Hierarchy顺序依次渲染的, 所以没法做drawcall 合并.

删除文字后 drawcall由10降低到2.
#### 发现新问题
将text从button移除, 独立出来,放到Hierarchy后列. draw call时高时低.
发现是text和button重叠时候造成drawcall 时高时低, 如果有重叠, drawcall会高一些.

### 总结:
* Unity 在ui 渲染上 按照Hierarchy次序(补充: 如果是script Instantiate的话, 以Instantiate顺序依次渲染)
* Unity会对同一区域做预处理(比如text覆盖在button上), 如果发现不能合并, 则会直接提交一次drawcall.
* **等待后续深入了解后修正观点**





