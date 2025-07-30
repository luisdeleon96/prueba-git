# 🎬 Sistema CineFácil

## Descripción
Sistema básico para gestionar funciones de cine, permitiendo registrar reservas, mostrar funciones disponibles y ver todas las reservas realizadas. Desarrollado como primer versión funcional para la empresa CineFácil.

## Funciones del programa
- Ingresar nombre del cliente y película deseada
- Mostrar funciones disponibles (predefinidas)
- Registrar cantidad de boletos
- Calcular total a pagar
- Mostrar resumen de reserva
- Guardar reservas en una lista
- Mostrar todas las reservas registradas (extra)

## Rama de mejora
En la rama `mejora-cancelar-reserva` agregué una función para cancelar una reserva según el nombre del cliente. Hice el merge a la rama principal (`main`) usando:

```bash
git checkout main
git merge mejora-cancelar-reserva
