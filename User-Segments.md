Did you come up with a cool segment that isn't yet ready to contribute to the the `powerlevel9k` codebase, but that you still want to share? Put them here!

### TaskWarrior Segment

This segment came from [#455](https://github.com/bhilburn/powerlevel9k/issues/455), and has the neat functionality of updating a multi-line segment based on the TaskWarrior status.

![quote-for-tw](https://cloud.githubusercontent.com/assets/1161295/24236482/ea9c2bea-0f6f-11e7-8586-4e981e563257.gif)

```
POWERLEVEL9K_PROMPT_ON_NEWLINE=true
setNewlinePrompt () {
    POWERLEVEL9K_MULTILINE_SECOND_PROMPT_PREFIX="%K{white}%F{black}\n $1 %f%k%F{white}%f $ "
}

quote () {
    if [ -n "$3" ]; then
        echo "quote only supports two args. did\nyou remember to use quotes when\ncreating a task?"
        return 1
    elif [ -z "$1" ]; then
        export QUOTE=`task _get 1.description`
        if [ -z "$QUOTE" ]; then
            echo "no tasks in queue, go do something else"
            echo "Setting quote to '.' "
            setNewlinePrompt "."
        else
            echo "Setting quote to first task from taskwarrior:" $QUOTE
            setNewlinePrompt $QUOTE
        fi
    elif [[ $1 = "help" || $1 = "h" ]]; then
        echo "\n quote is a lightweight facade to taskwarrior for use with Powerlevel9k's Second Prompt Prefix\n"
        echo   Options:
        echo -----------------------------------------------------------------------------
        echo   "  No args           ---   Calls first available task from taskwarrior."
        echo   "  help              ---   h - This help dialog."
        echo   "  list              ---   ls - A Wrapper for \'task next\'."
        echo   "  set  <taskID>     ---   s - Sets the quote prompt to description of specified task id."
        echo   "  done              ---   d - Completes the current task and sets quote to next task."
        echo   "  \"string\"          ---       \"string\" with no additional arguments, sets the quote prompt but no new task."
        echo   "  \"string\" add      ---   a - \"string\" followed by 'add' will set the quote and add a new task to taskwarrior.\n\n"
        echo   Examples:
        echo "-----------------------------------------------------------------------------\n"
        echo "   Create a task:"
        echo "      $ quote \"Edit Super Cool Project\" add"
        echo "      $ quote \"Write Blog Post\" a"
    elif [[ $1 = "list" || $1 = "ls" ]]; then
        task next
    elif [[ $1 = "set" || $1 = "s" ]]; then
        export QUOTE=`task _get $2.description`
        if [ -z "$QUOTE" ]; then
            export QUOTE=`task _get 1.description`
            if [ -z "$QUOTE" ]; then
                quote
            else
                echo "no task with id $2 in queue"
                echo "Setting quote to first available task: " $QUOTE
                setNewlinePrompt $QUOTE
            fi
        else
            echo "Setting quote to task id $2:" $QUOTE
            setNewlinePrompt $QUOTE
        fi
    elif [[ $1 = "done" || $1 = "d" ]]; then
        task /$QUOTE/ done
        task
        export QUOTE=`task _get 1.description`
        if [ -z "$QUOTE" ]; then
                quote
        else
            echo "Setting quote to next task: "$QUOTE
            setNewlinePrompt $QUOTE
        fi
    elif [ -z "$2" ]; then
        setNewlinePrompt $1
        echo "terminal quote set to " $1 "But no task has been created"
    elif [[ $2 = "add" || $2 = "a" ]]; then
        export QUOTE="$1"
        task "$1" add
        task
        setNewlinePrompt $1
    fi
}
# Initial state
quote "."
```


### WiFi on OSX

```zsh
POWERLEVEL9K_CUSTOM_WIFI_SIGNAL="zsh_wifi_signal"
POWERLEVEL9K_CUSTOM_WIFI_SIGNAL_BACKGROUND="blue"
POWERLEVEL9K_CUSTOM_WIFI_SIGNAL_FOREGROUND="yellow"

zsh_wifi_signal(){
        local output=$(/System/Library/PrivateFrameworks/Apple80211.framework/Versions/A/Resources/airport -I) 
        local airport=$(echo $output | grep 'AirPort' | awk -F': ' '{print $2}')

        if [ "$airport" = "Off" ]; then
                local color='%F{yellow}'
                echo -n "%{$color%}Wifi Off"
        else
                local ssid=$(echo $output | grep ' SSID' | awk -F': ' '{print $2}')
                local speed=$(echo $output | grep 'lastTxRate' | awk -F': ' '{print $2}')
                local color='%F{yellow}'

                [[ $speed -gt 100 ]] && color='%F{green}'
                [[ $speed -lt 50 ]] && color='%F{red}'

                echo -n "%{$color%}$ssid $speed Mb/s%{%f%}" # removed char not in my PowerLine font 
        fi
}
```