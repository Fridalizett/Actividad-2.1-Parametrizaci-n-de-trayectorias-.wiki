Welcome to the Actividad-2.1-Parametrizaci-n-de-trayectorias- wiki!

# Actividad 2.1 (Parametrización de trayectorias) 
**Implementar el código requerido para generar la parametrización de las siguientes trayectorias en un plano 2D**

![Captura de pantalla de 2023-03-29 16-52-37](https://user-images.githubusercontent.com/100945720/228685510-f988999a-6f60-4b83-a300-8700afe18a29.png)

```Matlab
%la proyecci-on de trayectoria
t=[0:0.01:2*pi];

%Se definen las funciones en 2D
x1 = 2*cos(t);
y1 = 2*sin(t);
comet (x1,y1)

```
![Captura de pantalla de 2023-03-30 15-06-12](https://user-images.githubusercontent.com/100945720/228964584-d57ba97d-c3a4-4c1f-a031-4ca56e424374.png)

```Matlab
%la proyecci-on de trayectoria
t=[-2*pi:0.01:2*pi];

%Se definen las funciones en 2D
x1 = cos(t);
y1 = sin(3*t);
comet (x1,y1)
```
![Captura de pantalla de 2023-03-30 15-18-18](https://user-images.githubusercontent.com/100945720/228966888-787fd04b-5c50-4920-9ed7-4ca41ac21f81.png)

```Matlab
%la proyecci-on de trayectoria
t=[0:0.01:2*pi];

%Se definen las funciones en 2D
x1 = 1.5*cos(t) - cos(20*t);
y1 = 1.5*sin(t) - sin(20*t);
comet (x1,y1)

```
![Captura de pantalla de 2023-03-30 15-31-51](https://user-images.githubusercontent.com/100945720/228969365-852458f8-5fc2-406f-be2d-168266bb5fcb.png)




**Obtener las siguientes trayectorias definidas a partir de curvas paramétricas**

     

    a) x =2t, y = (t−3t)/3, t ∈[−2,2]
    b) x =t−3sen(t), y = 4−3cos(t), t ∈ [0,10]
    c) x =3cos(t)−cos(3t), y = 4sin(3t), t ∈ [0,2π]
    d) x = cos(t) + 1/2cos(7t) + 1/3sen(17t), y = sen(t) + 1/2sen(7t) + 1/3cos(17t), t ∈ [0,2π]
    e) x =17cos(t)+7cos(17+7t), y = 17sen(t) −7sen(17t), t ∈ [0,2π]
    f) x =2cos(t), y = 2sen(t), t ∈ [0,14π]
    g) x =5t−4sen(t), y = 5−4cos(t), t ∈ [−2π,2π]
    h) x =4cos(t)+cos(4t), y = 4sen(t) −sen(4t), t ∈ [0,2π]
    i) x =sen(2t), y = sen(3t), t ∈ [0,2π]
    j) x =sen(4t), y = sen(5t), t ∈ [0,2π]

 **a) x =2t, y = (t−3t)/3, t ∈[−2,2]**

```Matlab
%la proyecci-on de trayectoria
t=[-2:0.01:2];

%Se definen las funciones en 2D
x=2.*t;
y=(t-3.*t)/3;
comet (x,y)
```

![Captura de pantalla de 2023-03-29 17-38-26](https://user-images.githubusercontent.com/100945720/228691486-08dcddd7-7610-4206-86c1-96b10d7cf9f0.png)

**b) x =t−3sen(t), y = 4−3cos(t), t ∈ [0,10]**


```Matlab
%la proyecci-on de trayectoria
t=[0:0.01:10];

%Se definen las funciones en 2D
x=t-3.*sin(t);
y=4-3.*cos(t);
comet (x,y)
```
![Captura de pantalla de 2023-03-29 17-54-15](https://user-images.githubusercontent.com/100945720/228693741-add411d7-4d51-4516-b2ef-55944665e1bd.png)


**c) x =3cos(t)−cos(3t), y = 4sin(3t), t ∈ [0,2π]**

```Matlab
%la proyecci-on de trayectoria
t=[0:0.01:2*pi];

%Se definen las funciones en 2D
x1=3.*cos(t)-cos(3.*t);;
y1=4.*sin(3.*t);
comet (x1,y1)
```
![Captura de pantalla de 2023-03-29 18-02-41](https://user-images.githubusercontent.com/100945720/228694728-41372cfd-b8dd-4402-bffb-ba59d924199b.png)


**d) x = cos(t) + 1/2cos(7t) + 1/3sen(17t), y = sen(t) + 1/2sen(7t) + 1/3cos(17t), t ∈ [0,2π]**

```Matlab

```


**e) x =17cos(t)+7cos(17+7t), y = 17sen(t) −7sen(17t), t ∈ [0,2π]**

```Matlab

```


**f) x =2cos(t), y = 2sen(t), t ∈ [0,14π]**

```Matlab

```


**g) x =5t−4sen(t), y = 5−4cos(t), t ∈ [−2π,2π]**

```Matlab

```


**h) x =4cos(t)+cos(4t), y = 4sen(t) −sen(4t), t ∈ [0,2π]**

```Matlab

```


**i) x =sen(2t), y = sen(3t), t ∈ [0,2π]**

```Matlab

```


**j) x =sen(4t), y = sen(5t), t ∈ [0,2π]**

```Matlab

```

