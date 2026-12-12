# dwm

# appinstall.sh安装脚本仅基本系统可用!

dwm配置分享

<img src="dwm.png" width="700" style="height: auto;">

### 相关博文教程
[从零开始dwm安装配置](https://aidens-fox.github.io/posts/ff86fd1c.html)

[短小精悍的终端-st](https://aidens-fox.github.io/posts/ff43cd43.html)

[Gruvbox配色主题补完计划](https://aidens-fox.github.io/posts/3d425d4d.html)

### 你需要安装的软件 
- clipmenu

- flameshot

- slock

- brightnessctl

### 使用字体：

JetBrainsMono Nerd Font

Sarasa Mono SC

### 关于状态栏
配置展示的图片状态栏需要在`.xinitrc`添加以下内容:

```
while true; do
time=$(date +"%Y-%m-%d-(0%u)")
timee=$(date +"%H:%M:%S")
audio_raw=$(wpctl get-volume @DEFAULT_AUDIO_SINK@)

if [[ "$audio_raw" == *"[MUTED]"* || "$audio_raw" == *"[NO]"* ]]; then
    audio="MUTED"
else
    audio=$(echo "$audio_raw" | awk '{print ($2 * 100)"%"}')
fi

if [[ "$(< /sys/class/net/wlp0s20f0u6/operstate)" == "up" ]]; then
    net_icon="*" 
else
    net_icon="-" 
fi

if ss -tln | grep  :7897; then #改成自己的代理端口
    proxy_str="+"  
else
    proxy_str="-"       
fi

xsetroot -name "^b#928374^ $proxy_str ^b#7c6f64^ $net_icon ^b#665c54^  $audio ^b#3c3836^ 󱑂 $time ^b#1d2021^ $timee "
   sleep 1s
done &

```

### 添加的补丁：

#### dwm补丁

dwm-actualfullscreen

dwm-resizecorners

dwm-alwayscenter

dwm-scratchpad

dwm-attachaside

dwm-status2d-systray

dwm-pertag

#### dmenu补丁

dmenu-caseinsensitive

dmenu-fuzzymatch

dmenu-numbers

#### st补丁

st-clipboard

st-colorschemes

st-copyurl

st-font2

st-scrollback-reflow-standalone-extended

### dwm添加的快捷键：

mod+` : 创建临时终端

mod+shift+f ： 真正全屏

mod+q : 锁屏

mod+v : 打开剪贴板

### st添加的快捷键:

alt+1~8: 切换终端主题

ctrl+1 : 放大字体

ctrl+2 : 缩小字体

ctrl+0 : 默认字体大小

alt+l : 复制网址
