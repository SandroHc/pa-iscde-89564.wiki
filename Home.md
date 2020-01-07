[interface]: https://github.com/SandroHc/pa-iscde-89564/blob/master/src/pa/iscde/minimap/extensibility/MinimapInspection.java

This is a minimap component for the Pidesco project. It provides a way to easily navigate the active file and to mark lines of code with tooltips.

# Functionality

This plugin can be extended to provide new inspection rules for the opened file in the Java Editor.


# Extensions
Currently, the minimap plugin extends the following plugins:

* [Java Conventions Checker](https://github.com/pvmpa-iscteiulpt/pa-iscde-73324) - highlight convention violations
* [Metrics](https://github.com/goncalodcorreia/pa.iscde.metrics) - highlight class metrics
* [Search](https://github.com/RodolfoFarinha/pa-iscde-88812) - highlight search terms
* [Tasks](https://github.com/livedtrid/pa-iscde-83454) - highlight tasks


# Extending my plugin

1. Clone the project (`git clone https://github.com/SandroHc/pa-iscde-89564.git`)
1. Import the project into your Eclipse workspace (_File > Open Projects From File System..._)
1. In your run settings (_Run > Run Configurations > Eclipse Application > [your configuration]_), enable the "pt.iscde.pidesco.minimap" in the "Plug-ins" tab and click "Add Required Plug-ins"
1. Create your own implementation of the [MinimapInspection interface][interface]. To have multiple inspections/rules, you will need to create multiple implementations.
1. In your `plugin.xml`, go to the Extensions tab and add a new extension (_Add... > "pt.iscte.pidesco.minimap.inspection"_).
1. With the new extension selected, provide the details for implementations you created in the right pane: fill the "class/id/name/description" fields. If you created more than one implementation, right-click the extension you created (in the Extensions tab), and select "_New > inspection_".


# API

In the interface provided ([MinimapInspection][interface]), the inspect method receives two parameters: `node`, and `context`. The `node` represents the current node (for a list of possible node types, see the table below). The `context` provides a way to change the source code style.

## Styling

A list of ways to markup the node being inspected (through the provided context).

| Method | Description |
| ----- | ----------- |
| `setForeground` | Changes the text color for the node being inspected.
| `setBackground` | Changes the background color for the node being inspected.
| `setStyle` | Changes the text style for the node being inspected.
| `setIcon` | Adds an icon to the node being inspected.
| `addTooltip` | Adds one tooltip to the node being inspected.
| `addTooltips` | Adds one or more tooltips to the node being inspected.

## Usage

To create your own inspection rules, you must create an implementation of the [interface][interface] provided, and listen for your desired node type.

The following example analyzes `MethodInvocation` nodes, changes the text color and style, and adds a tooltip with the name of the method being called.

```java
public class MyInpsectionRules implements MinimapInspection {
	@Override
	public void inspect(ASTNode node, InspectionContext context) {
		if (node instanceof MethodInvocation) {
			String methodName = node.getName().toString();
			int line = context.getLineStart();

			context.setForeground(Colors.PINK);
			context.setStyle(Styles.BOLD);
			context.addTooltip("METHOD BEING CALLED: " + methodName);
			context.addTooltip("LINE " + line);
		}
	}
}
```

## Node Types

A list of supported node types and examples.

| Node | Description | Example |
| ---- | ----------- | ------- |
| Block | Any block of code, usually between `{` and `}`. | <pre lang="java">{ int i; }</pre>
| Javadoc | A JavaDoc, usually present in a class/interface/field/method declarations. | <pre lang="java">/** Documentation */</pre>
| TypeDeclaration | A class/interface declaration. | <pre lang="java">public class Example {</pre>
| FieldDeclaration | A field declaration, inside of a class. | <pre lang="java">public int i;</pre>
| MethodDeclaration | A method declaration. | <pre lang="java">public void method() {</pre>
| MethodInvocation | A method invocation. | <pre lang="java">method();</pre>
| SingleVariableDeclaration | A variable declaration, inside of a method. | <pre lang="java">int i = 0;</pre>
| AnnotationTyleDeclaration | A annotation declaration. | <pre lang="java">public @interface Override {</pre>
| AnonymousClassDeclaration | An annonymous class declaration. | <pre lang="java">r = new Runnable() { public void run() { ... } });</pre>
| EnumDeclaration | An enum declaration. | <pre lang="java">public enum Month {</pre>
| EnumConstantDeclaration | An enum item. | <pre lang="java">public enum Month { JANUARY, FEBRUARY }</pre>
| ImportDeclaration | An import. | <pre lang="java">import java.util.List;</pre>
| ArrayCreation | An array creation. | <pre lang="java">int[] arr = new int[10];</pre>
| ArrayInitializer | An array creation with elements. | <pre lang="java">int[] arr = new int[] { 1, 2, 3 };</pre>
| ArrayAccess | An array access. | <pre lang="java">arr[0];</pre>
| BlockComment | A block comment. | <pre lang="java">/* comment */</pre>
| LineComment | A line comment. | <pre lang="java">// comment</pre>
| CreationReference | Instantiation of a class. | <pre lang="java">new ArrayList();</pre>
| ConditionalExpression | A conditional expression. | <pre lang="java">bool ? 100 : 200</pre>
| IfStatement | An `if` statement. | <pre lang="java">if (i > 10)</pre>
| SwitchExpression | A `switch` expression. | <pre lang="java">switch(i)</pre>
| SwitchCase | A `switch` case. | <pre lang="java">case 1: ... break;</pre>
| ForStatement | A `for` statement | <pre lang="java">for (int i = 0; i < 10; i++)</pre>
| EnhancedForStatement | A `for` each statement. | <pre lang="java">for (Object obj : list)</pre>
| WhileStatement | A `while` statement. | <pre lang="java">while (true)</pre>
| LambdaExpression | A lambda expresion. | <pre lang="java">(str) -> str.isEmpty()</pre>
| ReturnStatement | A return statement. | <pre lang="java">return i;</pre>