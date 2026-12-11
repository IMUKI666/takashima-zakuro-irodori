# 高岛柘榴 Irodori-TTS Speaker Embedding

这是为高岛柘榴训练的日语音色嵌入（Speaker Inversion）。Irodori-TTS 可以用它朗读输入的日语文本，推理时需另行加载基础模型。

## 文件

- `takashima-zakuro-ja.speaker.safetensors`，音色嵌入，49,264 字节。
- [`SHA256SUMS.txt`](SHA256SUMS.txt)，文件校验值。

## 使用

按 [Irodori-TTS 官方说明](https://github.com/Aratako/Irodori-TTS) 安装推理环境。在 Irodori-TTS 的代码目录下运行以下命令，将 `--ref-embed` 的值改成下载文件的实际路径。首次运行会下载所需基础模型。

~~~powershell
uv run infer.py --hf-checkpoint Aratako/Irodori-TTS-v4.1-Small --ref-embed ./takashima-zakuro-ja.speaker.safetensors --text "こんにちは。" --output-wav zakuro.wav
~~~

基础模型的使用条件见 [Irodori-TTS v4.1 Small 模型卡](https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small#-license--ethical-restrictions)。上游要求克隆或冒充个人声音前取得本人明确同意。

## 训练来源

训练语料来自游戏《素晴らしき日々》中高岛柘榴的日语对白。使用 Irodori-TTS 的 Speaker Inversion 冻结基础模型，只更新 16 × 768 的音色嵌入，发布第 1,800 步的最终检查点。

这是非官方同人模型。高岛柘榴角色、游戏录音及表演相关权利归各自权利人。原作素材的使用条件见 [ケロQ／枕著作权指南](https://www.keromakura.net/support/support/guideline.html)。

## 许可

发布者对其有权许可的音色嵌入成果采用 [CC BY-NC-SA 4.0](LICENSE)，要求署名、非商业性使用、相同方式共享。第三方权利按各自的条款处理。

建议署名为「高岛柘榴 Irodori-TTS Speaker Embedding，IMUKI666，[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)」。

## 校验

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ./takashima-zakuro-ja.speaker.safetensors
~~~
