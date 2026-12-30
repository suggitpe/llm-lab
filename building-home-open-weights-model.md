# A short blog on creating an open weights coding model

## Why?
Many frontier models in the environment to consume from.  Today tokens are cheap and our dependencies on them are more optional than critical.   Very soon we will have critical dependencies on them.  The fronteer models are just as good at coding as they are for marraige advice, legal advice on planning, emotional support, and even tips on heart surgery.  I only want to use it for building software.  With enterprise concentration risk on external harnesses like AWS Bedrock we are exposing ourselves to critual risk.  Trend in the market is towards sovereignty of services and models and away from this exposed cpncentration risk.

So lets have a go at building an open-weights model for building software.

## Steps taken

### Stage 1: preparation
* Rebuilt my Ubunti Linux environment (dual boot laptop), trashed Fedora given better support on Ubuntu
* Installed the usual favourites: Docker, JDK 21, Python3, Ollama.
* Opened acounts with:
	* [Hugging Face](https://huggingface.co/welcome) for models and datasets
	* [Weights and Biases](https://wandb.ai/site/) for loss curves and settings for training runs
* Key takeaways:
    * 

### Stage 2: run models locally
* We will use Ollama for this.  Some shortcuts on running them:
* Find all the models at https://ollama.com/library
* Today we are running `ollama run qwen3-coder`
* Key takeaways:
    * 