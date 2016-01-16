If you have a special configuration show it here!

#### Rules

1. Provide an awesome screenshot.
2. Provide your configuration.
3. Share your color scheme & font.

#### Configurations

##### bhilburn's configuration:

![Ben Hilburn's configuration screenshot](https://cloud.githubusercontent.com/assets/569571/12149820/af22eb06-b45a-11e5-99b3-8a383659fc5f.png)

This is the default theme configuration with no additional settings.

Color scheme is `Eighties-Dark` from [Gnome-Terminal Base16 Colors Themes](https://github.com/chriskempson/base16-gnome-terminal). Font is `DejaVu Sans Mono for Powerline Book`, 10pt.

##### dritter's configuration:

![bildschirmfoto 2015-09-28 um 23 58 47](https://cloud.githubusercontent.com/assets/1544760/10149938/0740fcae-663d-11e5-89cf-86a54c693a44.png)
```zsh
POWERLEVEL9K_MODE='awesome-patched'
POWERLEVEL9K_SHORTEN_DIR_LENGTH=3
POWERLEVEL9K_SHORTEN_STRATEGY="truncate_middle"
POWERLEVEL9K_STATUS_VERBOSE=false
POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(status os_icon load context dir vcs)
POWERLEVEL9K_RIGHT_PROMPT_ELEMENTS=(time)
POWERLEVEL9K_SHOW_CHANGESET=true
POWERLEVEL9K_CHANGESET_HASH_LENGTH=6
```
Used font is 13pt `SourceCodePro+Powerline+Awesome+Regular`.

Used color scheme is: [Solarized Darcula](https://github.com/mbadolato/iTerm2-Color-Schemes/blob/master/schemes/Solarized%20Darcula.itermcolors)

##### Kayant's configuration:

![Anthony's configuration screenshot](https://cloud.githubusercontent.com/assets/569571/12373633/b73e0de8-bc34-11e5-80af-38d512280601.png)

```zsh
POWERLEVEL9K_MODE='awesome-patched'
POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(os_icon root_indicator context dir vcs)
POWERLEVEL9K_RIGHT_PROMPT_ELEMENTS=(status time)
POWERLEVEL9K_PROMPT_ON_NEWLINE=true
POWERLEVEL9K_STATUS_VERBOSE=false
POWERLEVEL9K_TIME_FORMAT="%D{%H:%M \uE868  %d.%m.%y}"
export DEFAULT_USER="$USER"
```

The font is 10pt `SourceCodePro+Powerline+Awesome+Regular`, with the [Base 16 Google Dark](https://github.com/chriskempson/base16-gnome-terminal) color scheme.

##### giladgo's configuration:

![screen shot 2015-09-29 at 09 58 36](https://cloud.githubusercontent.com/assets/1915716/10157373/44017de4-6692-11e5-9c0f-0854eb882b8c.png)

```zsh
POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(context dir node_version vcs)
POWERLEVEL9K_RIGHT_PROMPT_ELEMENTS=(longstatus history time)
POWERLEVEL9K_TIME_FORMAT="%D{%H:%M:%S %d/%m/%Y}"
POWERLEVEL9K_NODE_VERSION_BACKGROUND='022'
```

The font is 16pt `Inconsolata for Powerline`, with the [Solarized Dark](https://github.com/mbadolato/iTerm2-Color-Schemes/blob/master/schemes/Solarized%20Dark.itermcolors) color scheme.

##### natemccurdy's configuration:

![nate powerlevel9k gif](http://i.imgur.com/wyBVZQy.gif)

```zsh
POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(time context dir vcs)
POWERLEVEL9K_RIGHT_PROMPT_ELEMENTS=(status rbenv)
POWERLEVEL9K_STATUS_VERBOSE=false
POWERLEVEL9K_SHORTEN_STRATEGY="truncate_middle"
POWERLEVEL9K_SHORTEN_DIR_LENGTH=3
```

Font is 14pt `Iconsolata for Powerline` with [Solarized Dark](https://github.com/mbadolato/iTerm2-Color-Schemes/blob/master/schemes/Solarized%20Dark.itermcolors) iterm2 colors.
