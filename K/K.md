---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
kernelspec:
  display_name: Python 3
  language: python
  name: python3
title: K
abstract: ""
authors:
  - name: Charlih Chen
exports:
  - format: typst
    template: lapreprint-typst
    output: _build/exports/typst/
---

# K

::::{grid} 1 2 2 2

:::{card} KTV
:link: /k/ktv
:header: ![KTV](images/ktv.jpg)
DIY KTV videos created by Charlih.

Read more →

:::

::::

## song json

```
song
  {
    "title": "用心良苦",
    "singer": "張宇",
    "writer": "十一郎",
    "language": "國語",
    "tag#1": "國語精選",
    "tag#2": "原聲原影",
    "id": "1"
  }
```

https://jsonforms.io/docs/multiple-choice/

```
language: {
  type: 'string',
  enum: ['國語','台語','客語','原住民語','粵語','英語','日語','韓語']
}
```

### dropdown list for language, tag#1, tag#2...

#### language

1. 國語
2. 台語
3. 客語
4. 原住民語
5. 粵語
6. 英語
7. 日語
8. 韓語

#### tag#1

* 卡通歌曲
* 原唱對翻唱
* 古典音樂改編
* 國語精選
* 團體大合唱
* 婚禮歌曲
* 教會歌曲
* 校園民歌
* 歌唱比賽
* 畢業歌曲
* 組曲
* 翻譯歌曲
* 電影主題曲
* 嗨歌
* 生日歌曲
* DIY KTV
* 李宗盛
* 羅大佑
* 十一郎
* 雨
* 過新年
* 美女泳裝版
* DJ版
* DIY字幕
* 貓
* 狗
* 魚
* AI
* RIP

#### tag#2

* 原聲原影
* 非原聲原影

```
{
  "type": "object",
  "properties": {
    "radioGroup": {
      "type": "string",
      "tag#2": [
        "原聲原影",
        "非原聲原影"
      ]
    }
  }
}
```
