# Neural Style Transfer

This project implements **Neural Style Transfer (NST)** using **Keras** and **TensorFlow**.  
NST generates a new image that combines the *content* of one image with the *artistic style* of another. The optimization is performed using a pre-trained **VGG19** convolutional neural network, balancing three loss components:  

- **Content Loss**: Preserves the high-level structure of the base (content) image.  
- **Style Loss**: Captures textures, colors, and patterns from the style image via Gram matrices.  
- **Total Variation Loss**: Encourages spatial smoothness and coherence in the generated image.  

The implementation follows the paper: [*A Neural Algorithm of Artistic Style*](http://arxiv.org/abs/1508.06576).

---

## 🚀 Features
- Uses **VGG19** trained on ImageNet for feature extraction.  
- Customizable weights for content, style, and variation losses.  
- Gradient-based optimization with learning rate decay.  
- Saves intermediate results every 100 iterations.  

---

## 📂 Example
- **Content Image**: Paris cityscape  
- **Style Image**: Van Gogh’s *Starry Night*  
- **Generated Image**: Paris in the style of *Starry Night*  

After training for ~4000 iterations, the final generated image blends the structure of Paris with the textures of Van Gogh’s painting.

---


