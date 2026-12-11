# Trash2Cash Vision

On the Trash2Cash website, you pick the material you’re recycling and enter its weight to get a reward estimate. I wanted to try taking one step out of that process. If someone brings in a plastic bottle, can I recognise it from a photo?

## How I built it

I used TensorFlow and Keras with MobileNetV2. In [trainvision.py](trainvision.py), I start with ImageNet weights, resize the photos to 224 × 224, and set aside 20% for validation. For the first 10 epochs, I keep MobileNetV2 frozen and train the classifier I added on top. Then I fine-tune the later layers for another five epochs. I use Matplotlib to plot training and validation accuracy and loss so I can compare how the model does on photos it trained on and photos it hasn’t seen.

The training script in this repo uses TrashNet’s six classes. One detail that matters for recycling is that PET bottles fall under the general “plastic” label. The model can get that label right and still tell me less than I’d want to know at a drop-off point.

[identify.py](identify.py) handles a single photo. Keras loads and resizes it, and I use NumPy to pick the highest-scoring class and look up its name. I used to divide the pixels by 255 in that script. The model already did that internally, so I was scaling every photo twice. I removed that extra step. The repo includes the training and prediction scripts. I haven’t published trained weights or an accuracy figure here yet.

## Why I’m collecting my own photos

I’ve worked with online datasets containing tens of thousands of PET bottle images, but I kept running into the same thing when I tried taking photos myself. The model would recognise a bottle in one shot, then I’d turn it slightly or the light would catch the plastic and it would get it wrong. At a recycling point, I can’t expect everyone to hold a bottle at just the right angle.

That’s why I’m building my own dataset now. I’m collecting photos of the kinds of bottles people actually bring in for recycling here in Nigeria, including different angles, lighting and glare. Once I have enough, I’ll retrain the model and set aside whole bottles for testing. That way, if it recognises one, I’ll know it hasn’t already seen another photo of that same bottle during training.
