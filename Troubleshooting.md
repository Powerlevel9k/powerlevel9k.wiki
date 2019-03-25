Here are some fixes to some common problems.

#### Gaps Between Segments

You can see this issue in the screenshot, below:

![](http://bhilburn.org/content/images/2014/12/font_issue.png)

Thankfully, this is easy to fix. This happens if you have successfully installed
Powerline fonts, but did not make a Powerline font the default font in your
terminal emulator (e.g., 'terminator', 'gnome-terminal', 'konsole', etc.,).

#### Segment Colors are Wrong

If the color display within your terminal seems off, it's possible you are using
a reduced color set. You can check this by invoking `echotc Co` in your
terminal, which should yield `256`. If you see something different, try setting
`xterm-256color` in your `~/.zshrc`:

    TERM=xterm-256color

#### Segment Separators are Wrong Color

If the segment separators in your prompt are a different shade than the segments themselves, like this:

![](https://raw.githubusercontent.com/wiki/bhilburn/powerlevel9k/images/terminal.png)

then the issue is your terminal emulator. This issue is most common in OSX's default `Terminal` application. If you are on OSX, you will need to use an alternative emulator, like [iTerm2](https://www.iterm2.com/) to see the proper colors.

This may also happen, if use `iTerm` and did not set your minimum contrast settings to zero:

![](https://user-images.githubusercontent.com/1544760/47321916-8adbeb00-d656-11e8-8583-e7045cc3ed00.png)

Or if you have a transparency set without checking 'Keep background colors opaque'

#### Strange Characters in Prompt

If your prompt shows strange character like this:

![](https://cloud.githubusercontent.com/assets/1544760/9156161/e0e584e6-3ed0-11e5-897a-2318a8e32d35.png)

it is most likely that you set `POWERLEVEL9K_MODE="awesome-patched"`, but
did not install an [awesome-terminal-font](https://github.com/gabrielelana/awesome-terminal-fonts). For most other modes, you need a [powerline-patched](https://github.com/powerline/fonts) font.

#### Character duplication on completion

This happens if your terminal does not use a correct encoding. To fix this in iTerm, got to `iTerm Preferences > Profiles > Text` and tick `Use Unicode Version 9 Width`.
![](https://user-images.githubusercontent.com/2707291/32367050-c47508be-c091-11e7-892d-efbfde8a7e24.png)

#### Wrong Icons in prompt

a.k.a. "Mediumgate". If you use `POWERLEVEL9K_MODE="awesome-fontconfig"` and some icons are wrong (like status showing the green Medium.com-"M" instead of a checkmark, this is most likely because the codepoints of your font changed. We try to fix these as soon as we discover that fonts have changed codepoints, and updating your Powerlevel9k code should solve the problem (see [#382](https://github.com/bhilburn/powerlevel9k/issues/382) for an example).

![](https://cloud.githubusercontent.com/assets/1544760/24082770/2bd1a600-0ccb-11e7-82bc-9f7fa0989376.png)

#### Strange Characters in a Segment Icon / Multiline Prompt Prefix

If you are seeing strings like this `\uXXXX` (where the XXXX are digits and letters), you need to change the way you declared your icon / prefix. In order to show a Unicode character and not the string, you have to use `$'\uXXX'`, e.g.
```zsh
P9K_MULTILINE_FIRST_PROMPT_PREFIX_ICON=$'Prompt \uF054 '
```
instead of
```zsh
P9K_MULTILINE_FIRST_PROMPT_PREFIX_ICON='\uF054 '   # this line won't work correctly
P9K_MULTILINE_FIRST_PROMPT_PREFIX_ICON="\uF054 "   # neither will this line
```

#### Strange Character / Segment Spacing

If your prompt looks like this:

![](https://cloud.githubusercontent.com/assets/1775878/13372667/ed7b7514-dd4d-11e5-9a8a-b7a8b1f07e1f.png)

It's likely you are using [iTerm2](https://www.iterm2.com/) and have "Double-Width Characters" enabled. Be sure this setting is **disabled**.

![](https://cloud.githubusercontent.com/assets/1775878/13372685/f8a0ef90-dd4e-11e5-9321-92f007dedf76.png)

#### Icons are cut off

If you notice cut off icons like this:

![](https://cloud.githubusercontent.com/assets/8657284/24179146/b80bea5e-0e83-11e7-8aa8-7341bb7df76e.jpeg)

It's probably because your terminal emulator is not capable of displaying double-width glyphs. KDEs `Konsole` is well known for such a behaviour. Luckily there is a workaround for that. Try adding a whitespace after the code point, example: `POWERLEVEL9K_HOME_SUB_ICON=$'\UE18D ' # <- Whitespace added`.
You can get a list of all icons by calling `get_icon_names`.

#### Background transparency

Some terminal emulators have a feature to reduce the opacity of the background. That does not play with powerline-like shell themes, because the segment separators are print in the foreground (so, are like text) and the transparency feature just adjusts the opacity of the background. So your segments will look like this:

![](https://cloud.githubusercontent.com/assets/1544760/24234122/fe7cdbb0-0f96-11e7-8120-5a556dd8808f.png)

Best fix: Some terminal emulators, like iTerm, allow you to keep background colors opaque while still making the terminal background transparent. See the checkbox in this screenshot:

![](https://user-images.githubusercontent.com/569571/29137170-64b02fca-7d0d-11e7-96de-e2bb4a939eb2.png)

Next best fix: Reduce the transparency in the settings of your terminal emulator (screenshot from iTerm):

![](https://cloud.githubusercontent.com/assets/1544760/24234168/283ba076-0f97-11e7-9232-15f16f0abfd9.png)

#### Broken Umlauts/UTF-8 characters

If you use a language other than English, it is quite likely that you set your computers `locale` to your own language. To display the icons in the P9k prompt correctly we must set a default locale. We chose `en_US.utf8`, because it is probably the most widespread locale in use. So, it might happen that you have `en_US.utf8` not installed, which will break your local characters. Folder names will appear like this:

![](https://cloud.githubusercontent.com/assets/1544760/24264322/55d01a62-1000-11e7-8812-d6b983187c8a.png)

To fix this problem, please install `en_US.utf8`. Don't worry, you do not have to overwrite your own locale.
To get a list of installed locales, type `locale -a`.

#### Gap After Right Prompt

Right Prompts (RPROMPTs) in ZSH have a gap between the last character of the prompt and the edge of your terminal emulator. You can see this in the image, below, where the top line is P9k and the bottom line is `tmux`:

![](https://cloud.githubusercontent.com/assets/8690075/24028137/e1f0ceae-0b20-11e7-8fec-984f47fc47ff.png)

Unfortunately, as explained [here](https://github.com/bhilburn/powerlevel9k/issues/420#issuecomment-283753317), this is a bug in ZSH. The workaround is to set `ZLE_RPROMPT_INDENT=0`, but this has the side effect of shifting your cursor when you press `TAB` (see [#364](https://github.com/bhilburn/powerlevel9k/issues/364)).

#### Terminal Starts with Error Code in Status Segment

If your terminal opens new windows or tabs reporting an error, which then goes away when you execute a command, it's usually something in your ZSH startup.

![powerlevel9k error when startup](https://i.stack.imgur.com/PBiXH.png)

To figure out what is generating a failure code, add `set -xe` to your `.zshrc` and restart your terminal. 

This was discovered in [this StackOverflow question](https://stackoverflow.com/questions/45513763/zshell-starting-with-an-error-showed-in-powerline9k-theme/45604612?noredirect=1#comment78204853_45604612).

#### Deletion of Characters when Tab-Completing

If, when tab-completing, your prompt deletes characters / lines, and you are an Oh-My-ZSH user, try disabling the `COMPLETION_WAITING_DOTS` option in your `zshrc`, [per this issue discussion](https://github.com/bhilburn/powerlevel9k/issues/668). 

#### Turn off `$LANG` and Colors Checking
If you need to disable terminal `$LANG` and colors checks in P9k, you can do so by defining these environment variables in your `zshrc`:
```
export POWERLEVEL9K_IGNORE_TERM_COLORS=false
export POWERLEVEL9K_IGNORE_TERM_LANG=false
```

#### ~/.zshrc:N: character not in range

[original issue][char-not-in-range-link]

This error for some reason happens only when trying to ssh to host with powerlevel9k configured.
If this error happens, then all the configuration variables following after the line **N** will be ignored and/or messed up..

The Error rendering results in that case look somewhat like this:

![ssh_incorrect](https://user-images.githubusercontent.com/10493450/36450949-5594d916-1644-11e8-94c5-c3cbc71e7793.png)

Expected results:

![correct](https://user-images.githubusercontent.com/10493450/36450951-55aa5d7c-1644-11e8-8091-43f29ee3520e.png)

This happens because custom config variables set this way:
```
...
POWERLEVEL9K_LEFT_SEGMENT_SEPARATOR=$'\uE0B0'
...
```

Although, IT RENDERS THE THEME PROPERLY (That is why it is so hard to find out), it must be set like:

```
...
POWERLEVEL9K_LEFT_SEGMENT_SEPARATOR="\uE0B0"
...
```
Otherwise it returns the error above...
Also, if it is set properly, but the error still appears (happens on Debian), then it is a locale problem which can be fixed by regenerating locales as described [here](https://askubuntu.com/questions/162391/how-do-i-fix-my-locale-issue). Please install `en_US.utf8` locale as well.

[char-not-in-range-link]: https://github.com/bhilburn/powerlevel9k/issues/750#issuecomment-366787223


#### Print Icon Function Not Working

Some segments (e.g. [dir](https://github.com/bhilburn/powerlevel9k#dir)) advise to use the `print_icon` function, to change a default icon. Use this can lead to the error message `command not found: print_icon`, depending on your runtime configuration. This is caused by the fact that you have used the function within your configurations before P9K get sourced and the function definition can be found.<br>
To handle this issue you should source the P9K main file on your own and define the configurations for it afterwards. This is possible, cause P9K will load the segment configuration just at runtime when a new prompt is opened. This is not the fact for the `POWERLEVEL9K_MODE` definition. This have to be placed before P9K get sourced.<br>

**To bring it down:**
 * Source P9K on your own to have control where it will be loaded.
 * Define the mode variable before source P9K.
 * Configurations that use functions from P9K itself have to be defined after sourcing it.
 * All other configurations doesn't bother where they are defined.

**Example Configuration:**
```zsh
POWERLEVEL9K_MODE="<mode>"
source $HOME/<where you placed p9k>/powerlevel9k.zsh-theme
POWERLEVEL9K_DIR_PATH_SEPARATOR=" $(print_icon 'LEFT_SUBSEGMENT_SEPARATOR') "
```

Furthermore it has to be mentioned, that using `print_icon` require the name of the [icon](https://github.com/bhilburn/powerlevel9k/blob/master/functions/icons.zsh) variable name. By this it does **not** have a leading `POWERLEVEL9K_` in front of the variable name. This could be perplexing, but `print_icon` will extend the given variable name automatically. So using the prefix would lead to `POWERLEVEL9K_POWERLEVEL9K_...` what does simply not exist.

#### Print_icon not found in Arch Linux
This issue has also been found in Arch Linux. Be sure to verify that your locale is set correctly. In LXC for example this is not done by default. Uncomment your locale in `/etc/locale.gen`, then run `locale-gen` and add your locale to `/etc/locale.conf`, as shown in the [Arch Wiki](https://wiki.archlinux.org/index.php/Installation_guide#Localization). The comments in [issue 639][print-icon-not-found-link] may be of interest as well.

[print-icon-not-found-link]: https://github.com/bhilburn/powerlevel9k/issues/639#issuecomment-337495818

#### P9k in the VSCode Terminal
To use P9k in VSCode, install a powerline font and then configure VSCode to use it, [as explained in this comment](https://github.com/bhilburn/powerlevel9k/issues/672#issuecomment-343748848). You can use a configuration like this in your `settings.json` for VSCode:

```
{
  "terminal.external.osxExec": "iTerm.app",
  "terminal.integrated.cursorBlinking": true,
  "terminal.integrated.enableBold": true,
  "terminal.integrated.fontFamily": "MesloLGL Nerd Font",
  "terminal.integrated.fontSize": 14,
  "terminal.integrated.rightClickCopyPaste": true,
}
```

#### Issues with Awesome-Terminal-Fonts having ? in prompts.

One note on Awesome-Terminal-Fonts: they do not come with the powerline icons (the segment-separator triangles) included. If you do not use a base font that has them already included, you have to include them yourself. One option for doing this is to copy the original powerline font into ~/.fonts (and to configure it in your fontconfig-configuration, of course).  You will need to configure them as a fallback font as you did for the rest of the fonts in these detailed [instructions](https://github.com/gabrielelana/awesome-terminal-fonts/wiki/OS-X).