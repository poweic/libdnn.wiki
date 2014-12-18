Introduction to Neural Network (何謂類神經網路)
=====

# 使用教學 

### 神經網路簡介及運作方式 

神經網路是眾多**分類器**的其中一種，它主要的功用在於幫你做分類，譬如說分辨出男生女生或是診斷有沒有得癌症等等。

要訓練這樣一個分類器（或機器），首先你需要有一些訓練資料(training data)以及這每筆訓練資料所對應的類別，稱作標記(label)或正確答案。
接著，你只要把這些訓練資料拿給機器看，並告訴他哪一筆屬於哪一種類別，機器就會在這學習的過程中，想辦法找出其中的關聯性。
往後你只要拿一筆它沒看過得新資料，它就有辦法告訴你這筆新資料屬於哪個類別。

舉個例子，假設你想弄出一台可以單從照片就分辨出蘋果還是橘子的機器，作法很簡單：拿一堆橘子和蘋果的照片給機器看，告訴它哪個是橘子哪個是蘋果（這個過程叫做學習）。當它看完了這些照片後，你就可以隨手拍一堆新的照片並問它「哪些是蘋果？」或是「請問這張比較像橘子還是蘋果？」之類的問題。
（你當然也可以拿一些很像橘子的蘋果耍它。）

另一個例子是健康診斷系統：試圖從病人的病歷中和各種資料中，找出潛在疾病的可能性。你可以拿年齡、性別、身高、體重、習慣、家族病史、藥物過敏等等當作判別的依據。假設我拿**年齡** (0 - 150歲)、**性別** (0是女性，1是男性)、**身高** (0 - 250公尺)、**體重** (0 - 500公斤)當作我的診斷依據，那我就可以用這四個**特徵**所組成的4維**特徵向量**來代表一位病人。

在機器學習的領域中，大多數的分類器都屬於**二元分類器** (例如: 蘋果與橘子，男人或女人，有生病還是沒有生病）。支持向量機（Support Vector Machine, SVM. 我找不到更好的翻譯了@_@）也是二元分類器的其中一種。這些二元分類器當然也是可以透過「一對多」或是「兩兩相比」的方法，對兩種以上的類別進行多類別的分類。

神經網路則是一種非常著名的**多類別分類器**，可以成千上萬的類別進行分類。（見 [clarifai](http://www.clarifai.com/) 以及 [Google在YouTube上做的語音辨識](http://static.googleusercontent.com/media/research.google.com/zh-TW//pubs/archive/41403.pdf))

(未完待續...)

# Tutorial

Here, I'll briefly discuss how to prepare your data and train your own neural network.

### Introduction to neural network.

Neural network is one of the many **classifiers** that can do classification, such as telling a man from women, diagnosing whether a patient has a cancer or not, etc.

To train a classifier, you need to provide a bunch of data with labels.
Then, you show it all the data you got and telling it which category each one of them belongs to.
Once it's well trained, it's able to tell you which category an unseen datum belongs to. (Pretty cool, huh?)

Take fruits for example, suppose you have some pictures of apple and orange and you want a machine that can tell apple from orange.
All you have to do is to show NN a bunch of pictures of fruit and tell it which one is apple and which one is orange.
After the training procedure, you might want to take some new photos and ask the machine "Which one is apple?" or "What does it look like? An apple or an orange?".
Of course, you can always fool a well trained machine by giving it an orange-like apple.
But as you might expect, once the machine seen it all, you'll find it hard to trick it anymore.

Another example is healthcare diagnostic system, where you're trying to find potential diseases for the patients given their medical records.
Age, gender, weight, height, habits, family history, medical allergies, etc. are all the information (or **features**) we can use.
Suppose we use only **age** (0 - 150 years old), **gender** (0 for female, 1 for male), **weight** (0 - 500 kg), **height** (0 - 250 meters), these 4 values then compose a 4-dimensional **feature vector** that represent the characteristics of a patient.
(Other features such as family history are also important, but it's your job to find a way to represent them in **real number**.)

Most of the classifiers in machine learning are **binary classifiers** (e.g., apple or orange, man or woman, diseased or not).
Support Vector Machine (SVM) is also one of them.
(Binary classifiers can always extends to multiclass classification by performing one-vs-all or all-pairs comparison.)
Neural network, on the other hand, is a **multiclass classifier**, which is known for its capability of performing multiclass classification with up to tens of thousands of categories (see [clarifai](http://www.clarifai.com/) and [speech recognition on YouTube performed by Google](http://static.googleusercontent.com/media/research.google.com/zh-TW//pubs/archive/41403.pdf)).

(to be continued...)