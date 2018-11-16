REAPER DAW核心词汇解释。

## List of Vocabularies
* Media: 媒体
* Take：层
  * 无间断的媒体片段
  * 相当于实录一遍的MIDI或音频片段
  * REAPER的Take可以包含MIDI、音频、图片、视频等信息。
  * 不同Take有独立的音量、Pan、音高、播放速度等信息
* Lane: 栏
  * 在Item内摆放Take的空间
  * 可以包含Take信息，也可以为空栏
* Channel： 通道
  * REAPER只有n通道的概念，每个轨道最高可以包含64个通道。
  * 传统意义上的单声道 = 一个声道；双声道 = 两个声道。
  * 通道可以理解成独立的信号信息端口
* Item： 块
  * 可移动的Track
  * 可包含n个Take，并可以同时播放所有take。
  * 主要功能为安排所包含take的位置及长度
* Comp
  * 多item之间的take组合
* Track: 音轨
  * 不受时间影响的信号接收
  * summing：把两个信号加在一起
  * 把所属item的信号融合在一起
* Folder Track：母音轨
  * 小总线
  * sum所包含track的信号
* Send
  * 映射某音轨上所播放的n个通道的媒体信息至另一个音轨上
* Master: 总线
  * 工程内导出之前所经过的最高层次的母音轨
* automation item
* arm recording
* FX
* JSFX
* time selection
* Theme
* Configuration
* loop point
* Envelope
* mcp,tcp
* Track control
* Toolbar