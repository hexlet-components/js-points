<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-points">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-points

[![CI](https://github.com/hexlet-components/js-points/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-points/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-points/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-points/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-points), образовательного проекта.

[![Gitpod ready-to-code](https://img.shields.io/badge/Gitpod-ready--to--code-blue?logo=gitpod)](https://gitpod.io/#https://github.com/hexlet-components/js-points/blob/master/index.js)

## Зачем это нужно

Точки на плоскости поверх [@hexlet/pairs](https://github.com/hexlet-components/js-pairs): точка это пара координат, отрезок это пара точек.

Нужна курсам, где на маленьком примере показывают, как из одного абстрактного типа собирается следующий, и почему пользователю точки неважно, что внутри лежит пара.

## Install

```sh
npm install @hexlet/points
```

## Usage example

```javascript
import {
  makePoint, getX, getY, toString, quadrant,
} from '@hexlet/points';

const point = makePoint(4, 5);
toString(point); // (4, 5)

getX(point); // 4
getY(point); // 5

quadrant(point); // 1
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-points/tree/master/docs)
