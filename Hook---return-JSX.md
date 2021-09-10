# return JSX

```
import React, { useState, useEffect } from "react";
import { Form, Button, Row, Col } from "react-bootstrap";
import MainScreen from "../../components/MainScreen";
import "./Kusapi.css";
import { useDispatch, useSelector } from "react-redux";
import { updateProfile } from "../../actions/userActions";
import Loading from "../../components/Loading";
import ErrorMessage from "../../components/ErrorMessage";

//import * as React from "react";
import { render } from "react-dom";
import { Chart } from "react-google-charts";
//
//import { Playground, PropsTable } from 'docz'
import Component from 'react-component-component';

const Kusapi = ({ location, history }) => {

  return (
    <MainScreen title="JSX HOOK - KUS API">
    </MainScreen>
  );
};

export default Kusapi;