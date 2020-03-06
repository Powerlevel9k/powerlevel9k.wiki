# Photonica Rain bow

![Screenshot](https://raw.githubusercontent.com/Photonico/Theme_Photonica/master/ZSH%3A%20Powerlevel/Screenshot%200.1.png)

* Monospaced Font: [Fira Comp](https://github.com/Photonico/Fira_Comp)

* Terminal Konsole: [Photonica](https://store.kde.org/p/1364808/)

```
#### Photonica Rainbow Dark

## General
    typeset -g POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(os_icon context dir vcs prompt_char)

## os_icon: os identifier
	typeset -g POWERLEVEL9K_OS_ICON_FOREGROUND="#FAFAFA"
	typeset -g POWERLEVEL9K_OS_ICON_BACKGROUND="#7864FA"
    # typeset -g POWERLEVEL9K_OS_ICON_CONTENT_EXPANSION='%B${P9K_CONTENT// }'   # Make the icon bold.

## context: user@hostname
    # Context color when running with privileges.
    	typeset -g POWERLEVEL9K_CONTEXT_ROOT_FOREGROUND="#FAFAFA"
    	typeset -g POWERLEVEL9K_CONTEXT_{REMOTE,REMOTE_SUDO}_FOREGROUND="#FAFAFA"
    	typeset -g POWERLEVEL9K_CONTEXT_{REMOTE,REMOTE_SUDO}_BACKGROUND="#28A0F5"
    # Default context color (no privileges, no SSH).
    	typeset -g POWERLEVEL9K_CONTEXT_FOREGROUND="#FAFAFA"
    	typeset -g POWERLEVEL9K_CONTEXT_BACKGROUND="#28A0F5"

## dir: current directory
	# Current directory background color.
		typeset -g POWERLEVEL9K_DIR_BACKGROUND="#00C878"
	# Default current directory foreground color.
		typeset -g POWERLEVEL9K_DIR_FOREGROUND="#FAFAFA"
	# Color of the shortened directory segments.
		typeset -g POWERLEVEL9K_DIR_SHORTENED_FOREGROUND="#FAFAFA"
	# Color of the anchor directory segments. Anchor segments are never shortened. The first segment is always an anchor.
		typeset -g POWERLEVEL9K_DIR_ANCHOR_FOREGROUND="#FAFAFA"
	# Display anchor directory segments in bold.
		# typeset -g POWERLEVEL9K_DIR_ANCHOR_BOLD=true

## prompt_char: prompt symbol
	# Green prompt symbol if the last command succeeded.
		typeset -g POWERLEVEL9K_PROMPT_CHAR_OK_{VIINS,VICMD,VIVIS,VIOWR}_FOREGROUND="#50D20F"
	# Red prompt symbol if the last command failed.
		typeset -g POWERLEVEL9K_PROMPT_CHAR_ERROR_{VIINS,VICMD,VIVIS,VIOWR}_FOREGROUND="#FA6428"

## vcs: git status
	# Version control system colors.
		typeset -g POWERLEVEL9K_VCS_CLEAN_BACKGROUND="#F0D200"
		typeset -g POWERLEVEL9K_VCS_MODIFIED_BACKGROUND="#F0D200"
		typeset -g POWERLEVEL9K_VCS_UNTRACKED_BACKGROUND="#F0D200"
		typeset -g POWERLEVEL9K_VCS_CONFLICTED_BACKGROUND="#F0D200"
		typeset -g POWERLEVEL9K_VCS_LOADING_BACKGROUND="#F0D200"

## status: exit code of the last command
    # Status on success. No content, just an icon. No need to show it if prompt_char is enabled as it will signify success by turning green.
		typeset -g POWERLEVEL9K_STATUS_OK_FOREGROUND="#50D20F"
		typeset -g POWERLEVEL9K_STATUS_OK_BACKGROUND="#505050"
    # Status when some part of a pipe command fails but the overall exit status is zero. It may look like this: 1|0.
		typeset -g POWERLEVEL9K_STATUS_OK_PIPE_FOREGROUND="#50D20F"
		typeset -g POWERLEVEL9K_STATUS_OK_PIPE_BACKGROUND="#505050"
    # Status when it's just an error code (e.g., '1'). No need to show it if prompt_char is enabled as it will signify error by turning red.
		typeset -g POWERLEVEL9K_STATUS_ERROR_FOREGROUND="#FA6428"
		typeset -g POWERLEVEL9K_STATUS_ERROR_BACKGROUND="#505050"
    # Use terse signal names: "INT" instead of "SIGINT(2)".
		typeset -g POWERLEVEL9K_STATUS_ERROR_SIGNAL_FOREGROUND="#FA6428"
		typeset -g POWERLEVEL9K_STATUS_ERROR_SIGNAL_BACKGROUND="#505050"
    # Status when some part of a pipe command fails and the overall exit status is also non-zero. It may look like this: 1|0.
		typeset -g POWERLEVEL9K_STATUS_ERROR_PIPE_FOREGROUND="#FA6428"
		typeset -g POWERLEVEL9K_STATUS_ERROR_PIPE_BACKGROUND="#505050"

## time: current time
    # Current time color.
		typeset -g POWERLEVEL9K_TIME_FOREGROUND="#FAFAFA"
		typeset -g POWEREVEL9K_TIME_BACKGROUND="#28A0F5"

## command_execution_time: duration of the last command
	# Execution time color.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_FOREGROUND="#FAFAFA"
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_BACKGROUND="#00C878"
	# Show duration of the last command if takes longer than this many seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_THRESHOLD="#00C878"
	# Show this many fractional digits. Zero means round to seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_PRECISION="#FAFAFA"LEVEL9K_TIME_BACKGROUND="#28A0F5"

## command_execution_time: duration of the last command
	# Execution time color.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_FOREGROUND="#FAFAFA"
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_BACKGROUND="#00C878"
	# Show duration of the last command if takes longer than this many seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_THRESHOLD="#00C878"
	# Show this many fractional digits. Zero means round to seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_PRECISION="#FAFAFA"
        typeset -g POWERLEVEL9K_CONTEXT_ROOT_BACKGROUND="#28A0F5"
    # Context color in SSH without privileges.
    	typeset -g POWERLEVEL9K_CONTEXT_{REMOTE,REMOTE_SUDO}_FOREGROUND="#FAFAFA"
    	typeset -g POWERLEVEL9K_CONTEXT_{REMOTE,REMOTE_SUDO}_BACKGROUND="#28A0F5"
    # Default context color (no privileges, no SSH).
    	typeset -g POWERLEVEL9K_CONTEXT_FOREGROUND="#FAFAFA"
    	typeset -g POWERLEVEL9K_CONTEXT_BACKGROUND="#28A0F5"

## dir: current directory
	# Current directory background color.
		typeset -g POWERLEVEL9K_DIR_BACKGROUND="#00C878"
	# Default current directory foreground color.
		typeset -g POWERLEVEL9K_DIR_FOREGROUND="#FAFAFA"
	# Color of the shortened directory segments.
		typeset -g POWERLEVEL9K_DIR_SHORTENED_FOREGROUND="#FAFAFA"
	# Color of the anchor directory segments. Anchor segments are never shortened. The first segment is always an anchor.
		typeset -g POWERLEVEL9K_DIR_ANCHOR_FOREGROUND="#FAFAFA"
	# Display anchor directory segments in bold.
		# typeset -g POWERLEVEL9K_DIR_ANCHOR_BOLD=true

## prompt_char: prompt symbol
	# Green prompt symbol if the last command succeeded.
		typeset -g POWERLEVEL9K_PROMPT_CHAR_OK_{VIINS,VICMD,VIVIS,VIOWR}_FOREGROUND="#50D20F"
	# Red prompt symbol if the last command failed.
		typeset -g POWERLEVEL9K_PROMPT_CHAR_ERROR_{VIINS,VICMD,VIVIS,VIOWR}_FOREGROUND="#FA6428"

## vcs: git status
	# Version control system colors.
		typeset -g POWERLEVEL9K_VCS_CLEAN_BACKGROUND="#F0D200"
		typeset -g POWERLEVEL9K_VCS_MODIFIED_BACKGROUND="#F0D200"
		typeset -g POWERLEVEL9K_VCS_UNTRACKED_BACKGROUND="#F0D200"
		typeset -g POWERLEVEL9K_VCS_CONFLICTED_BACKGROUND="#F0D200"
		typeset -g POWERLEVEL9K_VCS_LOADING_BACKGROUND="#F0D200"

## status: exit code of the last command
    # Status on success. No content, just an icon. No need to show it if prompt_char is enabled as it will signify success by turning green.
		typeset -g POWERLEVEL9K_STATUS_OK_FOREGROUND="#50D20F"
		typeset -g POWERLEVEL9K_STATUS_OK_BACKGROUND="#505050"
    # Status when some part of a pipe command fails but the overall exit status is zero. It may look like this: 1|0.
		typeset -g POWERLEVEL9K_STATUS_OK_PIPE_FOREGROUND="#50D20F"
		typeset -g POWERLEVEL9K_STATUS_OK_PIPE_BACKGROUND="#505050"
    # Status when it's just an error code (e.g., '1'). No need to show it if prompt_char is enabled as it will signify error by turning red.
		typeset -g POWERLEVEL9K_STATUS_ERROR_FOREGROUND="#FA6428"
		typeset -g POWERLEVEL9K_STATUS_ERROR_BACKGROUND="#505050"
    # Use terse signal names: "INT" instead of "SIGINT(2)".
		typeset -g POWERLEVEL9K_STATUS_ERROR_SIGNAL_FOREGROUND="#FA6428"
		typeset -g POWERLEVEL9K_STATUS_ERROR_SIGNAL_BACKGROUND="#505050"
    # Status when some part of a pipe command fails and the overall exit status is also non-zero. It may look like this: 1|0.
		typeset -g POWERLEVEL9K_STATUS_ERROR_PIPE_FOREGROUND="#FA6428"
		typeset -g POWERLEVEL9K_STATUS_ERROR_PIPE_BACKGROUND="#505050"
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_FOREGROUND="#FAFAFA"
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_BACKGROUND="#00C878"
	# Show duration of the last command if takes longer than this many seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_THRESHOLD="#00C878"
	# Show this many fractional digits. Zero means round to seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_PRECISION="#FAFAFA"LEVEL9K_TIME_BACKGROUND="#28A0F5"

## command_execution_time: duration of the last command
	# Execution time color.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_FOREGROUND="#FAFAFA"
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_BACKGROUND="#00C878"
	# Show duration of the last command if takes longer than this many seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_THRESHOLD="#00C878"
	# Show this many fractional digits. Zero means round to seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_PRECISION="#FAFAFA"# 		typeset -g POWERLEVEL9K_TIME_FOREGROUND="#FAFAFA"
		typeset -g POWEREVEL9K_TIME_BACKGROUND="#28A0F5"

## command_execution_time: duration of the last command
	# Execution time color.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_FOREGROUND="#FAFAFA"
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_BACKGROUND="#00C878"
	# Show duration of the last command if takes longer than this many seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_THRESHOLD="#00C878"
	# Show this many fractional digits. Zero means round to seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_PRECISION="#FAFAFA"LEVEL9K_TIME_BACKGROUND="#28A0F5"

## command_execution_time: duration of the last command
	# Execution time color.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_FOREGROUND="#FAFAFA"
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_BACKGROUND="#00C878"
	# Show duration of the last command if takes longer than this many seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_THRESHOLD="#00C878"
	# Show this many fractional digits. Zero means round to seconds.
		typeset -g POWERLEVEL9K_COMMAND_EXECUTION_TIME_PRECISION="#FAFAFA"
```