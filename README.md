# Hand Sign Recognition CNN - 97% Accuracy

A Convolutional Neural Network achieving **97.17% accuracy** on American Sign Language alphabet recognition (24 letters, excluding J and Z).

**Key Techniques:**
- **Architecture**: 4-layer CNN (32→64→128→128 filters) with MaxPooling and Dropout (0.5)
- **Data Preprocessing**: Image resizing (28×28 → 150×150), normalization, and augmentation (rotation, brightness adjustment, shear, horizontal flip)
- **Optimization**: Adam optimizer with custom parameters (lr=0.001, β₁=0.869, β₂=0.995)
- **Training Strategy**: EarlyStopping and ReduceLROnPlateau callbacks for efficient convergence
- **Dataset**: 27,455 training images + 7,172 test images across 24 classes

**Results**: Model converged in 20 epochs (out of 40 max) with **99.99%** training accuracy and **97.17%** validation accuracy, demonstrating excellent generalization on the Sign Language MNIST dataset.
