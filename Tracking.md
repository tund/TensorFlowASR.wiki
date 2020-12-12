* Conformer loss: the loss must be around 0-15, you can not test the model if the model hasn't learnt anything. About how many epoch, in my example I placed 20 epochs to reach the WER 6%. https://github.com/TensorSpeech/TensorFlowASR/issues/65
* (Conformer) loss: After changed to warmup_steps = 40000, the training got a better loss. https://github.com/TensorSpeech/TensorFlowASR/issues/33
* Just to follow up on this: Training is working fine now, I missed an outlier with long duration in my dataset. After removing it, training is progressing with ~2 batch/s. https://github.com/TensorSpeech/TensorFlowASR/issues/27
* Language model: For CTC model, the kenlm is supported, you can run scripts/install_ctc_decoders.sh to install baidu's ctc beam search and add the Scorer to text_featurizer. I'll update the example to make everything clearer. https://github.com/TensorSpeech/TensorFlowASR/issues/44

* TO-CHECK:
  * https://github.com/TensorSpeech/TensorFlowASR/issues/39
  * https://github.com/TensorSpeech/TensorFlowASR/issues/50
  * https://github.com/TensorSpeech/TensorFlowASR/issues/13
