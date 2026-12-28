# LibelulaProtectionBlocks

Fork de [LibelulaProtectionBlocks](https://github.com/ddonofrio/LibelulaProtectionBlocks) actualizado para **Paper 26.1.x / 1.21.x** con **WorldGuard 7.0.16**.

## Cambios respecto al original

- **Compatibilidad Paper 26.1.x / 1.21.x** — API actualizada
- **WorldGuard 7.x** — migración completa desde WG6
- **Fix crítico pb.yml** — guardado atómico via fichero temporal `.tmp` para evitar pérdida de datos en crash del servidor
- **Java 21** — requerido por Paper 1.21+
- Null checks mejorados en `LocationComparator` y `WorldGuardManager`

## 2.3.1

- **No se pierden protecciones:** si `pb.yml` no ha terminado de cargar, el plugin ya no lo guarda (antes lo dejaba vacío al apagar).
- **Una piedra con error no arrastra a las demás:** las que no se pueden cargar (por ejemplo, en un mundo que no existe) se apartan y se conservan en `pb.yml`.
- **Copia diaria** de `pb.yml` en `copias/` (las 14 últimas).
- **Alturas reales de cada mundo** (de -64 a 319 en el normal).
- Al arrancar dice cuántas protecciones hay puestas, sin poner y apartadas.

## Dependencias

| Plugin | Versión mínima |
|--------|---------------|
| Paper  | 1.21.x / 26.1.x |
| WorldGuard | 7.0.14+ |
| WorldEdit | 7.3+ |
| Vault | 1.7 (opcional, para tiendas) |

## Compilar

```bash
# Requiere Java 21 y Maven
mvn clean package

# El jar estará en:
target/LibelulaProtectionBlocks-2.3.1.jar
```

## Instalación

1. Copia el `.jar` en la carpeta `plugins/` de tu servidor
2. Asegúrate de tener WorldGuard y WorldEdit instalados
3. Reinicia el servidor

## Créditos

- Autor original: Diego D'Onofrio (ddonofrio)
- Fork WG7: lockerecca
