### TensorFlow

#### Instalacja:
```bash
sudo apt update
sudo apt install python3-dev python3-pip
sudo apt install libatlas-base-dev        # required for numpy
sudo pip3 install -U virtualenv           # system-wide install
pip3 install --user --upgrade tensorflow  # install in $HOME
```
#### Weryfikacja instalacji:
```
python3 -c "import tensorflow as tf; tf.enable_eager_execution(); print(tf.reduce_sum(tf.random_normal([1000, 1000])))"
```
Jeśli TensorFlow działa poprawnie powinien wyświetlić coś podobnego do `tf.Tensor(-596.2789, shape=(), dtype=float32)`.