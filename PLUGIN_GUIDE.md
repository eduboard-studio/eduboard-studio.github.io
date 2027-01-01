# EduBoard Studio — Plugin Developer Guide

EduBoard Studio uses Java's standard `ServiceLoader` SPI (`io.eduboard.studio.plugin.EduBoardPlugin`) so anyone can build modular `.jar` subject packs and classroom utilities.

---

## 1. Where Plugins Live

Drop any compiled plugin `.jar` file into your user plugins directory:
* **Windows**: `C:\Users\<YourName>\.eduboard-studio\plugins\`
* **macOS / Linux**: `~/.eduboard-studio/plugins/`

Then open **Add-ons → Manage Plugins → Rescan** inside EduBoard Studio (no app restart required).

---

## 2. Maven Project Setup

Create a standard **Java 21+ (Java 25 recommended)** Maven project with `eduboard-studio` as a `provided` dependency:

```xml
<dependencies>
    <dependency>
        <groupId>io.eduboard</groupId>
        <artifactId>eduboard-studio</artifactId>
        <version>1.1.1</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

---

## 3. Implementing `EduBoardPlugin`

Implement `io.eduboard.studio.plugin.EduBoardPlugin`:

```java
package com.example.myplugin;

import io.eduboard.studio.model.element.TextElement;
import io.eduboard.studio.plugin.EduBoardPlugin;
import io.eduboard.studio.plugin.PluginContext;

import javax.swing.*;
import java.util.List;

public class HelloClassroomPlugin implements EduBoardPlugin {

    @Override public String getId() { return "com.example.plugins.hello"; }
    @Override public String getName() { return "Hello Classroom Pack"; }
    @Override public String getSubjectCategory() { return "General"; }
    @Override public String getVersion() { return "1.1.1"; }
    @Override public String getDescription() { return "Stamps a welcome banner onto the active slide."; }
    @Override public Tier getRequiredTier() { return Tier.FREE; }

    @Override
    public void onLoad(PluginContext context) {
        System.out.println("Loaded: " + getName());
    }

    @Override
    public List<JMenuItem> createMenuItems(PluginContext context) {
        JMenuItem item = new JMenuItem("Insert Welcome Banner");
        item.putClientProperty("subCategory", "Quick Stamps");
        item.addActionListener(e -> {
            TextElement banner = new TextElement(280, 180, "Welcome to Class!", "#1971C2", 24);
            context.addElementToCurrentFrame(banner);
            context.repaintCanvas();
        });
        return List.of(item);
    }
}
```

---

## 4. Registering the Service Provider

Create the file:
`src/main/resources/META-INF/services/io.eduboard.studio.plugin.EduBoardPlugin`

Containing the fully qualified class name of your plugin:
```text
com.example.myplugin.HelloClassroomPlugin
```

---

## 5. Available `PluginContext` Capabilities

* `context.getMainWindow()` — Parent `Frame` for centering dialogs.
* `context.getCurrentTheme()` — Active `AppTheme` (detect Light Mode vs. Night Blackboard Mode and default ink hex).
* `context.addElementToCurrentFrame(BoardElement)` — Adds any native element (`Line`, `Rectangle`, `Ellipse`, `Triangle`, `Freehand`, `TextElement`, `TableElement`, `ImageElement`, `CoordinateSystem`) with full Undo/Redo support.
* `context.removeElementFromCurrentFrame(BoardElement)` — Removes an element from the active slide.
* `context.getSelectedElements()` — Inspects elements currently selected on the canvas.
* `context.repaintCanvas()` — Refreshes the canvas immediately.
