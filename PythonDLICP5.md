
**1.Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)**
-----------------------
solution
->here we imported keras libraries , and used recurrent neural network .It is good for sequence of data , which uses less tensor operations with good computation.whereas LSTM, and Gru are good for long sequence of text because it uses gates . RNN is having long term memory loss if data is huge .in RNN,  we will give one word as input and get some encoded integer output.it should remember that word while we pass next word as input to RNN.

->here we preprocessed by lowering and removing other chars except ^[A-Za-z0-9]., then we used tokenizer and converted to sequences, then used label encoder to convert into categorical values

-> now we are fitting the data and checking the accuracy we got 0.6656 , and then saving the model
-> 





![](https://github.com/SumanthMedavarapu/PythonDLICP5/blob/master/output/1.JPG)


![](https://github.com/SumanthMedavarapu/PythonDLICP5/blob/master/output/2.JPG)


![](https://github.com/SumanthMedavarapu/PythonDLICP5/blob/master/output/3.JPG)


![](https://github.com/SumanthMedavarapu/PythonDLICP5/blob/master/output/4.JPG)


![](https://github.com/SumanthMedavarapu/PythonDLICP5/blob/master/output/5.JPG)
