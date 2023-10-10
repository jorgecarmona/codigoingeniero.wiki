# Import Statements

The order of imports is as follows: 

* React 
  *  To differentiate between React hooks and hooks created by engineers, the React namespace is always used.
  *  Example: React.useState, React.useEffect, React.useRef, etc.
* External libraries
* Customized Components 
* Images
* CSS
* Utilities 
* API calls

Separate the groups with a breakline.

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