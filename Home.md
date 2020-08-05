Welcome to the transmission-streaming wiki!

## English Introduce
Transmission-streaming is a fork of transmission, and it's for streaming. Set a file to high priority, then the file will download progressively (beginning of file will download first), so you can watch video just wait a moment.
In technology, it split file to at most 65 chunks, first chunk has priority 65, and last one will be 1, middle chunks priority decreasing one by one. (actually, last chunk will reset to 65, because some type of file index at the end of file, such as zip file). see function calculatePiecePriority at libtransmission/torrent.c .

## 中文介绍
Transmission-streaming是transmission的一个分支，目的是为了串流（边下边播）。把任意文件设置为高优先级，那这个文件内部会按顺序下载，所以一会儿就能用播放器播放这个文件了。
技术上，就是把文件分成最多65份，第一份的优先级是65，最后一份是1，中间的依次递减。（实际上最后一份会被重置为65，因为某些格式的文件是在文件末尾索引，例如zip文件）。参考libtransmission/torrent.c中的calculatePiecePriority函数。
