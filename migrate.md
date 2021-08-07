## TrMenu from 3.0-pre9 or earlier v3 version is better migrated to 3.0-pre12 and above.
> Although TabooLib-pre29 and later versions have automatic migration, we still recommend you to migrate according to the following instructions to avoid migration failure.

After TabooLib 6.0.0 released the preview version, it has been adapted to the server above 1.17.
However, its framework is greatly changed, which may cause some features of TrMenu to be different from that of TabooLib 5.x.
Therefore, some content needs to be manually migrated to quickly update to TrMenu-pre12.

## Migration instructions
To help you update to the latest version faster, some mandatory and optional (optional) migration options are marked below.
### Configuration file
#### [Optional] settings.yml
Because TabooLib 6.x updated the feature of automatically detecting the language of the executor, the node `Options.Language` was removed,
Just remove the relevant nodes located in the configuration file:
```
Options:
  Language: en_US
```
#### [Required] lang/*.yml (ie all language files)
Because TabooLib 6.x has updated the function of automatically updating configuration files, in order to better realize automatic updating of configuration files.
Therefore, the language file is required to be'flattened' instead of'multi-level', so the original language file format cannot be read again.

Suggestion: Delete all language files in the `plugins/TrMenu/lang` directory.