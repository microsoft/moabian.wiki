Once you are connected to your moab, you can use the following tools:

## `splash ` - Displays the current splash page:

```CLI
 · IP         http://192.168.1.200   
 · OS         Raspbian GNU/Linux 10 (buster)
 · Kernel     Linux 5.10.103-v7l+ armv7l
 · Load       0.08 0.18 0.16
 · CPU        54.5° C
 · URL        https://aka.ms/moabian
 · FW         3.3.2301608
 ○ Moabian    3.3.0 · main:D177
```
 
*  IP         - the web address of the Moab Camera View page. This shows what the Moab sees. Ctrl + Click on the link to open in your browser. 
*  OS         - Current version of Raspian
*  Kernel     - The current Linux kernel version
*  Load       - Current CPU load`
*  CPU        - CPU Temperature (Celsius)
*  URL        - Link to this repo.  Ctrl + Click on the link to open in your browser. 
*  FW         - Current version of the Moab firmware
*  ○ Moabian  - Current version of the Moabian OS and the Branch  

## `bot` - Moab diagnostic tools

Usage:
    bot [command]

COMMANDS:
* `bot version`  - display firmware version string
* `bot reset`    - fast firmware and menu restart
* `bot fw_reset` - fast firmware restart
* `bot log`      - firwmare log stream (CTRL-A Q to quit)
* `bot shell`    - firmware shell (advanced)
* `bot fanon`    - force fan on
* `bot fanoff`   - force fan off
* `bot csv`      - show csv file
* `bot 4up`      - 4-up tmux console for logs (CTRL-O Q to quit)
* `bot 2up'      - 2-up tmux console for logs (CTRL-O Q to quit)

## `brains` - list brains