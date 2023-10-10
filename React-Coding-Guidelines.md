# Import Statements

El orden de importaciones son: 

* React 
  *  Para poder diferenciar entre hooks de React y hooks creados por ingenieros, siempre se utilizar el namespace de React
  *  Ejemplo: React.useState, React.useEffect, React.useRef, etc.
* Librerias externas 
* Componentes Customisados 
* Imagenes
* CSS
* Utilerias 
* Llamados API

Cada uno lleva un salto de linea para separar el grupo.

```
import React from 'react'

import Dialog from 'mui';

import Avatar from './avatar/avatar';
import Badge from "./badge/badge";
import Card from './card/card';
import Footer from './footer/footer';
import Header from './header/header';

import nocheEstrellada from "./nocheEstrellada.jpg"

import {getDate} from './utilities/date';

import {getData} from '../../redux/slices';

import './App.css';
```