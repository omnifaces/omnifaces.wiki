PrimeFaces adds its `theme.css` and `primeicons.css` in its own `HeadRenderer`, while the `<h:head>` is being rendered.
That is too late for `CombinedResourceHandler`, so by default each of them is a separate request.

The solution is to add them as component resources before the page is rendered.
`CombinedResourceHandler` then combines them, and the `HeadRenderer` of PrimeFaces skips them because they are already there.

The code below works with Mojarra and MyFaces.
PrimeFaces 16 and 17 differ only in how the name of the theme is determined.

## 1. Create a `PhaseListener`

This is the version for PrimeFaces 17:

```java
/*
 * Copyright OmniFaces
 *
 * Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with
 * the License. You may obtain a copy of the License at
 *
 *     https://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on
 * an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the
 * specific language governing permissions and limitations under the License.
 */
package com.example;

import jakarta.faces.component.UIOutput;
import jakarta.faces.context.FacesContext;
import jakarta.faces.event.PhaseEvent;
import jakarta.faces.event.PhaseId;
import jakarta.faces.event.PhaseListener;

import org.primefaces.context.PrimeRequestContext;

public class PrimeFacesStylesheetProcessor implements PhaseListener {

    private static final long serialVersionUID = 1L;

    @Override
    public PhaseId getPhaseId() {
        return PhaseId.RENDER_RESPONSE;
    }

    @Override
    public void beforePhase(PhaseEvent event) {
        FacesContext context = event.getFacesContext();

        if (context.getPartialViewContext().isAjaxRequest()) {
            return;
        }

        PrimeRequestContext primeContext = PrimeRequestContext.getCurrentInstance(context);
        String theme = getTheme(context, primeContext);

        if (primeContext.getApplicationContext().getConfig().isPrimeIconsEnabled()) {
            prependStylesheet(context, "primefaces", "primeicons/primeicons.css");
        }

        if (theme != null && !theme.isBlank() && !"none".equals(theme)) {
            prependStylesheet(context, "primefaces-" + theme, "theme.css");
        }
    }

    private static String getTheme(FacesContext context, PrimeRequestContext primeContext) {
        return primeContext.getTheme();
    }

    private static void prependStylesheet(FacesContext context, String library, String name) {
        UIOutput stylesheet = new UIOutput();
        stylesheet.setRendererType("jakarta.faces.resource.Stylesheet");
        stylesheet.getAttributes().put("library", library);
        stylesheet.getAttributes().put("name", name);
        context.getViewRoot().addComponentResource(context, stylesheet, "head");
        stylesheet.getParent().getChildren().add(0, stylesheet);
    }

}
```

On PrimeFaces 16, `PrimeRequestContext#getTheme()` does not exist. Use this `getTheme()` method in the class above:

```java
private static String getTheme(FacesContext context, PrimeRequestContext primeContext) {
    String param = primeContext.getApplicationContext().getConfig().getTheme();
    String theme = param == null ? "saga" : context.getApplication().evaluateExpressionGet(context, param, String.class);

    if ("saga".equals(theme) || "arya".equals(theme) || "vela".equals(theme)) {
        return theme + "-blue";
    }

    return theme;
}
```

## 2. Register it in `faces-config.xml`

```xml
<application>
    <resource-handler>org.omnifaces.resourcehandler.CombinedResourceHandler</resource-handler>
</application>
<lifecycle>
    <phase-listener>com.example.PrimeFacesStylesheetProcessor</phase-listener>
</lifecycle>
```

That's all. Keep the `HeadRenderer` of PrimeFaces: it also renders `PrimeFaces.settings`, the error pages and the theme configurator.

## Notes

- The theme must come before `components.css`. That's why the code puts it at the start of the head resources.
- The locale file, such as `locale-en.js`, can still be a separate request.
- The `PrimeFacesResourceProcessor` and `PrimeFacesScriptProcessor` classes of PrimeFaces Extensions replace the `HeadRenderer`. Don't use them together with the code above. They render the script with `PrimeFaces.settings` before the combined script, so the settings are not applied.
- For PrimeFaces 15 and older, see the [previous version of this page](https://github.com/omnifaces/omnifaces/wiki/Combine-hardcoded-PrimeFaces-resources-using-CombinedResourceHandler/68517dd248eca9da0b15304b3ca684756d1daa5c).
