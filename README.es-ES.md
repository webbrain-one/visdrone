

# VisDrone

Incluye implementaciones en PyTorch y Darknet para el conjunto de datos [VisDrone](http://www.aiskyeye.com/).

```
git clone https://github.com/zhaobaiyu/visdrone.git <path-to-repository>
```

## doc

[yolo.md](https://github.com/zhaobaiyu/visdrone/blob/master/doc/yolo.md) Contiene algunos recursos sobre YOLO.

[dataset.md](https://github.com/zhaobaiyu/visdrone/blob/master/doc/dataset.md) Sobre la estructura y el formato de los conjuntos de datos Pascal VOC, MS COCO y VisDrone.

## darknet

[Yolo v3 with darknet](https://pjreddie.com/darknet/yolo/)

### Instalar el framework de darknet

[Installing Darknet](https://pjreddie.com/darknet/install/)

```
git clone https://github.com/pjreddie/darknet.git <path-to-darknet>
cd <path-to-darknet>
wget https://pjreddie.com/media/files/yolov3.weights
wget https://pjreddie.com/media/files/yolov3-tiny.weights
# cuda or opencv option needs to modify Makefile, see the website above
make
```

### Scripts para la transformación del conjunto de datos

[visdrone\_vid\_transform.py](https://github.com/zhaobaiyu/visdrone/blob/master/darknet/scripts/visdrone_vid_transform.py) Para el problema de detección de objetos en video de VisDrone, este script convierte los datos al formato requerido por la implementación de Yolov3 Darknet, con una estructura de directorios similar a Pascal VOC.

[visdrone\_det\_transform.py](https://github.com/zhaobaiyu/visdrone/blob/master/darknet/scripts/visdrone_det_transform.py) Para el problema de detección de objetos en imágenes de VisDrone, este script convierte los datos al formato requerido por la implementación de Yolov3 Darknet.

Ejecute el siguiente comando dos veces, respectivamente para `VisDrone2018-VID-train` y `VisDrone2018-VID-val`:

```
cd <path-to-dataset>
cp <path-to-repository>/darknet/scripts/visdrone_vid_transform.py .
python visdrone_vid_transform.py
```

### Preparar archivos de configuración

```
cd <path-to-darknet>
cp <path-to-repository>/darknet/cfg/visdrone.data cfg/
# visdrone_det.data for detection problem
cp <patn-to-repository>/darknet/cfg/yolov3-visdrone.cfg cfg/
cp <path-to-repository>/darknet/data/visdrone.names
```

Modifique `<path-to-darknet>/cfg/visdrone.data`:

```
classes= 10
train  = <path-to-visdrone-train-dataset>/images.txt
valid  = <path-to-visdrone-val-dataset>/images.txt
names = data/voc.names
backup = backup
```

### Modificar hiperparámetros de entrenamiento

Modifique `<path-to-darknet>/cfg/yolov3-visdrone.cfg`:

```
[net]
# Testing
# batch=1
# subdivisions=1
# Training
batch=64
subdivisions=8
....
```

### Entrenamiento

```
cd <path-to-darknet>
./darknet detector train cfg/visdrone.data cfg/yolov3-visdrone.cfg darknet53.conv.74
```

## PyTorch

Implementación de PyTorch desde cero.

El código aún no está completo.
