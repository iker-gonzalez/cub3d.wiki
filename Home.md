## Definiciones

- **Raycasting:** técnica de representación utilizada en gráficos por computadora y geometría computacional. Es capaz de crear una perspectiva tridimensional en un mapa bidimensional.
- **DDA (Digital Differential Analysis):** fast algorithm typically used on square grids to find which squares a line hits (for example to draw a line on a screen, which is a grid of square pixels)

## Lógica

1. The idea is to check at every side of a wall the ray will encounter. We give each square width 1, so each side of a wall is an integer value and the places in between have a value after the point. Now the step size isn't constant, it depends on the distance to the next side:

![Idea](https://drive.google.com/file/d/1Y8q13TFLcvnhNbR4kkCa-_miY37_Vf6a/view?usp=sharing)

## References

- Reference to the [subject](https://github.com/iker-gonzalez/42_cursus/blob/main/_PDFs/en.subject_cub3d.pdf) of the project.
- [Step by step explanation](https://harm-smits.github.io/42docs/projects/cub3d) (4 series)