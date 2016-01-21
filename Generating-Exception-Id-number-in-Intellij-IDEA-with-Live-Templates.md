To add ability to generate Eid in Intellij IDEA, you can use Live Templates.

1. Go to `File` > `Settings` > `Editor` > `Live Templates`
1. Inside section `plain`, add (button `+`) new Live Template
1. Name newly created template, simply, `'e'` (`Abbreviation` field), and paste description as `Exception ID (Eid)`
1. Set scope to `Java` > `String` (this makes auto completion only active inside String literal) and `JavaScript` > `Other`.
1. In Template Text field put simply: `$EID$`
![](http://i.imgur.com/oi6gSgu.png)
1. Click edit variables
1. Paste `date("yyyyMMdd:HHmmss")` into expression
![](http://i.imgur.com/BDhWfo2.png)

That's it. Now inside your code type, and hit <kbd>Tab</kbd> after you write `e` character into String literal:

```java
throw new EidRuntimeException("e");
```

After hitting <kbd>Tab</kbd> key

![](http://i.imgur.com/2Gm6Vsp.png)