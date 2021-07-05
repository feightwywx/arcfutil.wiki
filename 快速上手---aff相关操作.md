**注意！本快速上手教程针对arcfutil中的aff包。若您想了解songlist和sortassets等cli工具的用法，请参阅对应的文档。**

**本快速上手教程旨在让您对aff包有一个大致的了解，并能简单应用，而非详尽细致的介绍。若您想了解aff包中各组件的详细信息，请参阅对应的文档。**

**如非特别提及，本快速上手教程使用的arcfutil版本为0.5.1。**

***

# 在开始之前

欢迎使用`arcfutil`。在开始之前，请先通过pip安装它：

```commandline
pip install -U arcfutil
```

若要直接通过源代码使用，请将项目`src/`目录下的`arcfutil`文件夹添加到您的项目目录下。建议Python版本不低于3.8。

之后，在项目中导入`aff`包：

```python
from arcfutil import aff
```

完成！现在您可以使用arcfutil提供的aff相关组件了。

# 第一个项目

新建一个.py文件，然后填入以下代码：

```python
from arcfutil import aff

afflist = aff.AffList(
    aff.Timing(0, 222.22),
    aff.Tap(0, 1),
    aff.Hold(0, 100, 2),
    aff.Arc(0, 200, 0, 1, 's', 1, 0, 0, True, [0, 100, 200]),
    aff.TimingGroup(
        aff.Timing(0, 222.22),
        opt='noinput'
    ),
    offset=248
)

aff.dumps(afflist, '0.aff')
```

运行这段Python代码，会在当前工作目录下生成一个`0.aff`文件，内容为：
```
AudioOffset:248
-
timing(0,222.22,4.00);
(0,1);
hold(0,100,2);
arc(0,200,0.00,1.00,s,1.00,0.00,0,none,true)[arctap(0),arctap(100),arctap(200)];
timinggroup(noinput){
timing(0,222.22,4.00);
};
```

恭喜！您得到了一个offset为248，初始bpm为222.22，并且有一个地键，一个长条，一根带有3个天键的黑线的Arcaea谱面文件。

# 谱面描述

`arcfutil`利用对象来描述Arcaea谱面中的各种元素（天键被视作黑线的一部分）。如上所述：

```python
afflist = aff.AffList(
    aff.Timing(0, 222.22),
    aff.Tap(0, 1),
    aff.Hold(0, 100, 2),
    aff.Arc(0, 200, 0, 1, 's', 1, 0, 0, True, [0, 100, 200]),
    aff.TimingGroup(
        aff.Timing(0, 222.22),
        opt='noinput'
    ),
    offset=248
)
```

首先，`AffList`对象是`*.aff`文件的等价形式，用于存储Note对象并提供一些对note整体操作的方法。您可能已经注意到了其内部的`TimingGroup`对象，它与`AffList`类似，用于描述时间组。`AffList`与`TimingGroup`类都是一个称为`NoteGroup`的，基于`list`的自定义列表的派生类。要建立一个`NoteGroup`或者其衍生形式，只需要如上所示以参数的形式传入Note对象（以及属性，如果有）。也可以将现有的可迭代对象（`list`，`tuple`或是另一个`NoteGroup`）作为参数输入，例如：

```python
a_normal_list = [
    aff.Timing(0, 222.22),
    aff.Tap(0, 1),
    aff.Hold(0, 100, 2),
    aff.Arc(0, 200, 0, 1, 's', 1, 0, 0, True, [0, 100, 200]),
    aff.TimingGroup(
        aff.Timing(0, 222.22),
        opt='noinput'
    )
]

afflist = aff.AffList(
    a_normal_list,
    offset=248
)
```

得到的结果与上面直接传入`Note`对象的例子相同。

您可能已经注意到，要将`NoteGroup`对象以字符串形式输出非常便利，只需调用`str()`函数即可。另外，上述例程中没有展示全部特性（如TimingPointDensityFactor）,对于这些细节，请参阅对应的文档。

对于`Note`而言，情况与上述的类似，它们在初始化时需要输入参数，调用`str()`函数就能转换成字符串的形式。同样，上述例程没有展示全部特性，如`Timing`类的`bar`属性有默认值`4.00`，以及`SceneControl`对象等。如果编写过`*.aff`文件，应当能很快上手这些类。

# Note操作

`Note`操作主要有修改属性和调用方法两种形式。例如有`Tap`对象`foo = aff.Tap(0, 2)`：

将Tap的轨道设置为3号轨：

```python
foo.lane = 3
```

将Tap镜像：

```python
foo.mirror()
```

就像在可视化编辑器中那样。同样，也可以对一个`NoteGroup`进行这样的操作。例如对前文所述的`AffList`对象`afflist`可以做如下操作：

将AffList的TimingPointDensityFactor设置为`2`：
```python
afflist.density = 2
```

将AffList时间整体偏移300ms：
```python
afflist.offsetto(300)
```

# 读取与写入

在我们的第一个程序中，有如下语句：

```python
aff.dumps(afflist, '0.aff')
```

这条语句将`afflist`写入工作目录下的`0.aff`文件中。**请注意！如果`0.aff`文件已经存在，`aff.dumps()`函数将会覆盖其中的内容。如果想要向文件中追加内容，请使用`aff.extends()`函数：**

```python
aff.extends(afflist, '0.aff')
```

如要读取`*.aff`文件，则使用`aff.loads()`函数：

```python
afflist = aff.loads('0.aff')
```

如果您想自己处理文件操作的部分，则使用`aff.load()`和`aff.dump()`函数。在此不再赘述。

# 小结

以上就是对`arcfutil`中aff操作部分的概述。受篇幅限制，具体用法以及快速生成常用配置的`generate`包没有介绍，请参阅后续文档。祝玩得开心！
