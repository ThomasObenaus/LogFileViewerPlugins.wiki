## LineStats plugin

This small plugin is dedicated for counting the occurrence of log-lines. The user can define filters to identify log-lines that should be considered in the statistic. For each filter the absolute amount of occurrence and the occurrence per second will be displayed.

### Overview 
![Overview](https://github.com/ThomasObenaus/LogFileViewerPlugins/blob/master/misc/linestats/wiki/wiki_complete.png)

1. Text-field for entering a new filter.
2. Button **_[+]_** for adding the filter specified in 1. 
3. Button **_[open-folder]_** for loading filters from file.
4. Button **_[-]_** for deleting the selected filters.
5. Button **_[file export]_** for exporting the previously defined filters to file.
6. Button **_[clock]_** for enabling/disabling the text-field for clock-definition.
7. The time that was elapsed since you have started to trace the log-line statistics.
8. Button **_[stop/start]_** for starting/stopping to trace the log-line statistics.
9. Button **_[save to file]_** for saving the statistics to file.

### Add a new filter
![Add a new filter](https://github.com/ThomasObenaus/LogFileViewerPlugins/blob/master/misc/linestats/wiki/wiki_addfilter.png)

For adding a new filter you simply have to type a regular expression into the text-field show in the image above and press the **_[+]_** or enter. After adding a filter each log-line matching the specified regular expression will be counted and applied to this filter. 

#### Filter
To define a filter you can specify a **regular expression**. You don't have to add a trailing and leading 'any-caharacter' ('.*')
* filter 'ello wo' matches 'Hello world', 'hello world' and 'hello wolve'
* filter 'Clock: [0-9][0-9]:[0-9][0-9]' matches 'Clock: 09:30' and 'Clock: 19:30' but NOT 'Clock: 9:30'

Attention the filter is assumed to be **case sensitive** (e.g. the filter _'Hello'_ matches 'Hello world' but NOT 'hello world').

### Delete a filter
![Delete a filter](https://github.com/ThomasObenaus/LogFileViewerPlugins/blob/master/misc/linestats/wiki/wiki_delete_filter.png)

To delete one or multiple filters you simply have to select the filters to be deleted and press the **_[-]_** button.

### Define a clock
![Define a clock](https://github.com/ThomasObenaus/LogFileViewerPlugins/blob/master/misc/linestats/wiki/wiki_define_clock.png)

Some log-files contain log-lines printed from different sources with time-stamps of different clocks. It is not possible to compute the elapsed time if there are two or more clocks mixed in the log-file. Without being able to compute the elapsed time the plugin can't compute the lines per second for the specified filters. This computation is only possible if there is at most one clock. For being able to work with log-files containing more than one clock you can define a filter. This filter will guarantee that only the matching log-lines will be used to compute the elapsed time. So if you define the filter in a manner that only log-lines with one clock will remain, everything works well. 

To define a clock you simply have to press the **_[clock]_** button and enter a regular expression in the text-field appearing right next to the **_[clock]_** button. This filter will cause, that for counting log-lines, computing statistics and the elapsed time, only the matching log-lines will be taken into account. The remaining log-lines, not matching the filter, will be ignored. 