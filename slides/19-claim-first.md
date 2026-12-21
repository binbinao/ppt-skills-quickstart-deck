---
type: process
title: claim-first 每页只走五步 red-green 循环
claim: 每页先写 claim 与验收标准，再用检查和渲染逐轮补证据
direction: horizontal
notes: claim-first 的循环一次只处理一张 slide。第 1 步先写 claim 与验收标准，这是 red 的起点；第 2 步写正文、载体与 notes，让证据跟上断言；第 3 步跑 deckkit check，用确定性检查发现缺字段、溢出或占位内容，0 error 0 warning 才是 green；第 4 步跑 deckkit render 生成 PNG，进入视觉 seam；第 5 步实际打开每个 PNG 目检，发现溢出、截断或空白太多就修内容根因，不要缩小字号。重要规则是：每次修改后都要重跑 deckkit check 与 deckkit render，并重新查看受影响的页面，不能凭推理声称通过。
---
## 写 claim 与验收
先写断言与验收，再补证据

## 写 slide 与 notes
补内容、载体与口播要点

## 跑 deckkit check
跑 check，错误码指出要改哪里

## 跑 deckkit render
跑 render 出 PNG，生成 PDF

## 目检并修复
目检发现溢出，就改并重跑
