## Experiment Overview - April 17, 2024

### Starting Point: Initial Thoughts and Experiment with MNIST
The concept for this project sparked after observing a common shortfall in AI models—particularly, their tendency to "hallucinate" or misclassify images with high confidence, even when faced with completely unrelated categories. Intrigued by the concept of neural networks misidentifying images of unfamiliar objects as either a dog or a cat with unwarranted certainty, I wondered if the solution might be as straightforward as incorporating an additional "unknown" output neuron in the network.

#### Experiment Design:
To explore this idea, I designed an experiment using the MNIST dataset, renowned for its simplicity and widespread use in the machine learning community. To challenge the network's ability to handle unknowns, I augmented this dataset with diverse images from three distinct sources:
- **Quick, Draw! dataset**: A collection of doodle images which are vastly different in style and content from handwritten digits.
- **National Museum of American History Dataset**: Featuring a variety of artifacts which would not typically be seen in the MNIST dataset.
- **Random Noise Images**: To simulate completely unstructured and unknown data.

All images from these additional sources were labeled as 'unknown'. I then trained a convolutional neural network (CNN) on this expanded dataset, curious to see how well it could learn to categorize these images as unknowns.

#### Results:
The experiment yielded promising results: the modified CNN classified 99% of the non-MNIST images as 'unknown'. This initial success led me to ponder the broader implications and potential simplicity of this approach in handling OOD data.

### Deepening Understanding: Insights from Sharon Yixuan Li's Tutorial
Motivated by these results, I sought to deepen my understanding of OOD detection. I found a comprehensive resource in a tutorial by Sharon Yixuan Li from the ICCV 2023 conference, which discussed the current landscape of OOD detection in deep learning.

#### Key Takeaways:
- **Data Requirement**: One significant challenge highlighted was the extensive data requirement to effectively train models to recognize 'unknown'. This raised questions about the scalability of my initial approach.
- **Methodological Diversity**: The tutorial introduced various methods employed in the field, such as Energy-Based OOD detection and modifications in training algorithms to better adapt models for OOD scenarios.

This deeper insight helped me realize the complexities involved in effectively implementing OOD detection systems and prompted further experimentation.

[Watch the tutorial here](https://www.youtube.com/watch?v=hgLC9_9ZCJI&ab_channel=AndreiBursuc)

### Reflecting on Challenges and Moving Forward
This learning phase underscored several challenges:
- **Distribution Assumption**: Many methods assume a Gaussian distribution of features within each class, which may not hold true for complex real-world data.
- **Scalability and Generalization**: The ability of methods that use synthetic or auxiliary OOD data to scale and generalize across different tasks remains questionable.

Inspired by these insights, I conceptualized a new experiment: training a network to classify all new data as 'unknown', akin to a human encountering an unfamiliar object for the first time.

#### New Experiment Design:
Using the CIFAR-100 dataset, known for its diversity, I modified a tiny CNN to classify any new category it encountered as 'unknown'. The goal was for the network to learn and subsequently recognize these categories upon subsequent exposures.

#### Outcomes and Reflections:
The results were less successful than anticipated, leading to a series of questions about possible improvements:
- Could the network's architecture be too simplistic?
- Were the hyperparameters not optimally set?
- Does the method's premise fundamentally overlook aspects of how neural networks generalize from seen to unseen data?

These reflections are guiding the next steps in the project, which will involve reassessing the experimental setup and possibly exploring more sophisticated architectures like ResNet.

[Link to detailed experiment results and code](#)

### Next Steps
The journey continues as I plan to refine the experimental design, explore different network architectures, and adjust the training strategies. This process will aim to better capture the 'unknown' pattern in a variety of data sets, bringing us closer to robust OOD detection.

Stay tuned for more updates as the project progresses.
