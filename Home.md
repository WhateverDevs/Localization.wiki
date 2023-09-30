# Setup

After installing the package, there are some steps you need to do to get started.

## Configuration and Dependency Injection

First of all, make sure you have setup
a [Configuration system](https://github.com/WhateverDevs/Core/wiki/Configuration-System) from the Core, because you will
need it for the localization to work.

Next, create a localizer configuration in your assets folder. You can do that
with `Create/WhateverDevs/Localization/UserConfiguration`.

Setup the configuration name and the selected language by default.

Add the configuration to your configuration manager installer.

> Since version 0.2.0, the Localization package uses another scriptable for project-only settings, like the folder in resources in which languages are stored in. Create it with `Create/WhateverDevs/Localization/InternalSettings`.

> Also remember to setup the injection of persisters into the configuration as described in the Configuration system documentation. You probably want to go with a setup with a default config persister and a user override option.

Once you have done that, create an installer with `Create/WhateverDevs/DI/Localization`, reference the project settings in it and add it to your project
context.

## Importing keys and values

Our system works with a key-value approach. Each text to be displayed has a key and that key has a value for each of the
available languages in the application.

The easiest way to create the document to import is to use [Google Sheets](https://docs.google.com/spreadsheets/u/0/).
Create a new sheet that has Key-Language1-Language2-etc on the first row and keys and values on the subsequent rows.

You can find an example of this
file [here](https://docs.google.com/spreadsheets/d/138bO8wfkjkVsRuBtcULuebSl0cgU1pL9fJxGIrBbuLk/edit?usp=sharing).

To import your file into Unity, share the file as a public link by clicking the share button and generating a link that
has public visibility.

> It's very important that the link is public. We haven't implemented Google Drive authentication to make the process as easy as possible, so the editor needs public access to the link.

![](Images/ShareLink.png)

Once you have your link, return to Unity and open `WhateverDevs/Localization/GoogleDrive`. A window will open in which
you'll have to reference the config and then paste the link.

![](Images/Import.png)

Hit the `Download and Parse` button to import the values.

The languages on your sheet will have appeared on the `Resources/Languages` folder. You will see that each language
contains a dictionary with each key and value.

That should be everything you need to get the system setup. Of course, you can import the file as many times as you want
and it will override the previous keys and values.

# Usage

## Localized TextMesh Pro

The
behaviour [LocalizedTextMeshPro](https://github.com/WhateverDevs/Localization/blob/master/Runtime/Ui/LocalizedTextMeshPro.cs)
should cover your needs in most cases. Attach it to an object with a TextMesh Pro text and set the localization key you
want to use on that text.

![](Images/Behaviour.png)

If you want to modify the text by script, you can reference this behaviour and call the `SetValue(string key)` method.

Whenever the language is updated, the text will update automatically.

## Creating your own localized behaviours

The
default [LocalizedTextMeshPro](https://github.com/WhateverDevs/Localization/blob/master/Runtime/Ui/LocalizedTextMeshPro.cs)
behaviour is the best example you can have. Have a look at it and you should be able to implement your own without
issue.

## Changing the language

To change the currently displayed language, call the `SetLanguage()` method of the localizer. Here is an easy example of
how to create a language dropdown with a TextMesh Pro dropdown:

````c#
using System.Collections.Generic;
using TMPro;
using WhateverDevs.Core.Runtime.Common;
using WhateverDevs.Localization.Runtime;
using Zenject;

namespace Varguiniano.HeberGoesBackOnAnAdventure.Runtime.Configuration.Ui
{
    /// <summary>
    /// Manager for the language dropdown on the configuration tab.
    /// </summary>
    public class LanguageDropdown : LoggableMonoBehaviour<LanguageDropdown>
    {
        /// <summary>
        /// Reference to the actual dropdown.
        /// </summary>
        public TMP_Dropdown Dropdown;

        /// <summary>
        /// Reference to the localizer.
        /// </summary>
        [Inject]
        public ILocalizer Localizer;

        /// <summary>
        /// Cached language Ids.
        /// </summary>
        private List<string> languageIds;

        /// <summary>
        /// Set the dropdown options.
        /// Subscribe to value change.
        /// </summary>
        private void OnEnable()
        {
            SetOptions();

            Localizer.SubscribeToLanguageChange(SetOptions);
        }

        /// <summary>
        /// Unsubscribe.
        /// </summary>
        private void OnDisable()
        {
            if (Dropdown != null) Dropdown.onValueChanged.RemoveListener(OnValueChanged);
        }

        /// <summary>
        /// Sets the options on the dropdown.
        /// </summary>
        private void SetOptions()
        {
            // Unsubscribe first just in case.
            Dropdown.onValueChanged.RemoveListener(OnValueChanged);
            
            Dropdown.options.Clear();

            List<TMP_Dropdown.OptionData> optionData = new List<TMP_Dropdown.OptionData>();

            languageIds = Localizer.GetAllLanguageIds();

            for (int i = 0; i < languageIds.Count; ++i)
                optionData.Add(new TMP_Dropdown.OptionData(Localizer[languageIds[i]]));

            Dropdown.AddOptions(optionData);

            Dropdown.value = Localizer.GetCurrentLanguageId();

            Dropdown.onValueChanged.AddListener(OnValueChanged);
        }

        /// <summary>
        /// Called when the dropdown changes its value.
        /// </summary>
        /// <param name="index">The new value.</param>
        private void OnValueChanged(int index)
        {
            Logger.Info("New language: " + languageIds[index] + ".");
            Localizer.SetLanguage(languageIds[index]);
        }
    }
}
````

## Overriding the configuration

The configuration class can be overriden if you want to add more values to it.

The default [LocalizerConfigurationFile](https://github.com/WhateverDevs/Localization/blob/master/Runtime/LocalizerConfigurationFile.cs) class
is the best example of this implementation.

> You will also need to override the [GoogleSheetLoaderWindow](https://github.com/WhateverDevs/Localization/blob/master/Editor/GoogleSheetLoaderWindow.cs) class in versions previous to 0.2.0.

# Auto downloading the file

> Available since version 0.1.17.

Are your tired of forgetting to download the Google Sheet everytime you hit play? You can create a build hook (supported by the [Core](https://github.com/WhateverDevs/Core/wiki/Build-Proccessing-Hooks)) using `Create/WhateverDevs/Localization/BuildHook` or a play hook (supported by [our default editor buttons](https://github.com/WhateverDevs/DefaultToolbarButtons)) using `Create/WhateverDevs/Localization/PlayHook` to auto download the file every time you hit play or build the project, so you can completely forget about it.

# Runtime text post processing

> Available since 0.2.4.

There are two ways you can inject runtime data into a text.

## Passing modifiers

All methods in the interface [ILocalizer](https://github.com/WhateverDevs/Localization/blob/master/Runtime/ILocalizer.cs) support overrides to pass extra parameters. When generating the text, instances of {number} within the text will be replaced by the corresponding parameter passed. 

For example, for a key that translates to `Hello {0}, I'm {1}.`, passing `Álvaro` and `Varga` as parameters will result in generating the text `Hello Álvaro, I'm Varga.`

> A similar behaviour is available in versions previous to 0.2.4 but only through the [LocalizedTextMeshPro](https://github.com/WhateverDevs/Localization/blob/master/Runtime/Ui/LocalizedTextMeshPro.cs) behaviour, not the Localizer.

## Custom postprocessors

The Localizer Project Settings file can have a list of postprocessors that you can add to further modify the text after localizing it. This package comes with a simple example to create a substring replacer. You can create it with `Create/WhateverDevs/Localization/TextPostProcessors/ReplaceSubstring`, don't forget to add it to the project settings file.

An example of using this processor could be to be able to have line breaks in texts (since Google Sheets doesn't like that in its cells). In this example, you will type `{LineBreak}` in you sheet and it will be replaced with `\n` at runtime:

![LibreBreakReplacer](https://github.com/WhateverDevs/Localization/assets/3752289/e1480946-5073-4880-bd01-4da7ddd1927f)

You can override the default [Localizer](https://github.com/WhateverDevs/Localization/blob/master/Runtime/Localizer.cs) class to have your own custom Localizer class pass extra parameters to this processors through the PreparePostProcessorExtraParams method. This could allow, for example, to pass a reference to your Player Data in order to have `{PlayerName}` replaced with your player's name. However, if the data isn't on scene, you can directly reference it on the scriptable postprocessor for an easier use. Finally, these post processors are queued for dependency injection, so you can also inject the dependencies directly.

Here is a simple example of replacing the player name using dependency injection: 

```c#
using UnityEngine;
using Varguiniano.YAPU.Runtime.Characters;
using Varguiniano.YAPU.Runtime.Player;
using WhateverDevs.Localization.Runtime.TextPostProcessors;
using Zenject;

namespace Varguiniano.YAPU.Runtime.Localization.PostProcessors
{
    /// <summary>
    /// Text post processor that replaces a substring with the player's name.
    /// </summary>
    [CreateAssetMenu(menuName = "YAPU/Localization/TextPostProcessors/InjectPlayerName", fileName = "InjectPlayerName")]
    public class InjectPlayerName : LocalizedTextPostProcessor, IPlayerDataReceiver
    {
        /// <summary>
        /// Original substring to replace.
        /// </summary>
        [SerializeField]
        private string OriginalSubstring = "{PlayerName}";

        /// <summary>
        /// Reference to the player character data.
        /// </summary>
        [Inject]
        private CharacterData playerCharacter;

        /// <summary>
        /// Replace the substring.
        /// </summary>
        /// <param name="text">Text to post process.</param>
        /// <param name="extraParams">Extra parameters provided. May vary per application.</param>
        /// <returns>True if the text was successfully postprocessed.</returns>
        public override bool PostProcessText(ref string text, params object[] extraParams)
        {
            text = text.Replace(OriginalSubstring, playerCharacter.Name);
            return true;
        }
    }
}
```