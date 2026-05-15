## 在DictTango中添加AI Prompt
1. 在DictTango App 主窗口中点击 **AI Pprompt** (如果是极简模式，AI相关的功能会自动隐藏，需要在"设置" -> "用户界面" 中关闭极简模式
2. 在AI Pprompt列表窗口中点击右上角的添加图标，打开添加AI 服务界面
3. 在添加AI Prompt窗口，完成以下内容填写
- **AI服务:** AI服务的提供者， 如果还没有添加AI服务，请点击 [这里](https://github.com/Jimex/DictTango-Android/wiki/%E6%B7%BB%E5%8A%A0AI%E6%9C%8D%E5%8A%A1) 查看添加AI服务的指引
- **Prompt 名称:** Prompt的名称，用于显示，或者在Javscript函数中调用 [为词典内容批量添加AI功能](https://github.com/Jimex/DictTango-Android/wiki/%E4%B8%BA%E8%AF%8D%E5%85%B8%E5%86%85%E5%AE%B9%E6%89%B9%E9%87%8F%E6%B7%BB%E5%8A%A0AI%E5%8A%9F%E8%83%BD)
- **描述:** AI Prompt的描述，仅用于显示
- **应用模块:** 暂时没有特别用处
- **Prompt 文本** Prompt 文本，可以使用占位符{INPUT_CONTENT}, 当调用AI Prompt时，会把{INPUT_CONTENT}替换成输入来源的内容
- **输入来源:** 当在普通查词模式或者阅读模式调用AI Prompt时，Prompt文本中的占位符{INPUT_CONTENT}的输入来源，
- **输出目标:** 当在普通查词模式或者阅读模式调用AI Prompt时, AI 结果的输出目标
> **词典内容视图** -> 直接替换当前词典内容显示输出

> **弹出窗口** -> 在弹出窗口中显示AI结果

> **读出来** -> 把AI结果以TTS的形式读出来

> **剪贴板** -> 把AI结果复制到剪贴板

- **把结果放入缓存:** 把AI结果放进缓存，下次有同样的Prompt文本+输入时直接读取缓存的内容
- **缓存过期时间:** 设置缓存的保存时间，超过后将会自动清除

4. 在测试Tab中进行测试，测试完成后保存


<img width="1008" height="2244" alt="image" src="https://github.com/user-attachments/assets/a034ac6b-90ac-4cb3-a4db-80923ad5a2e4" />

<img width="1008" height="2244" alt="image" src="https://github.com/user-attachments/assets/f41dbfaa-c09d-4603-a7aa-f8c6bb60c943" />

<img width="1008" height="2244" alt="image" src="https://github.com/user-attachments/assets/4f1d67bf-a331-42ee-b911-bca495867e2e" />




