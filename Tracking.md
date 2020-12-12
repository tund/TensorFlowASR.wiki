* Conformer loss: the loss must be around 0-15, you can not test the model if the model hasn't learnt anything. About how many epoch, in my example I placed 20 epochs to reach the WER 6%. https://github.com/TensorSpeech/TensorFlowASR/issues/65
* (Conformer) loss: After changed to warmup_steps = 40000, the training got a better loss. https://github.com/TensorSpeech/TensorFlowASR/issues/33
* Just to follow up on this: Training is working fine now, I missed an outlier with long duration in my dataset. After removing it, training is progressing with ~2 batch/s. https://github.com/TensorSpeech/TensorFlowASR/issues/27


* TO-CHECK:
  * https://github.com/TensorSpeech/TensorFlowASR/issues/39
