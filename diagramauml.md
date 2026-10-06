```mermaid

classDiagram
    %% Generalizaciones
    Usuario <|-- PersonalBanco
    Usuario <|-- PersonalHospital
    InstitucionMedica <|-- BancoDeSangre
    InstitucionMedica <|-- Hospital

    %% Clases y Atributos (Sin métodos, visibilidad ni navegabilidad)
    class Usuario {
        String idUsuario
        String nombre
        String rut
        String correo
        String telefono
    }

    class PersonalBanco {
        String codigoEmpleado
        String area
    }

    class PersonalHospital {
        String cargo
        String departamento
    }

    class InstitucionMedica {
        String idInstitucion
        String nombre
        String direccion
        String telefono
    }

    class BancoDeSangre {
        double capacidadMaximaLitros
    }

    class Hospital {
        String nivelComplejidad
    }

    class Donante {
        String rut
        String nombre
        String tipoSangre
        String factorRh
        Date fechaNacimiento
    }

    class Donacion {
        String idDonacion
        Date fecha
        int volumenTotalML
        String estado
    }

    class MuestraSangre {
        String idMuestra
        String tipoSangre
        String factorRh
        int volumenML
        Date fechaExtraccion
        Date fechaCaducidad
        String estado
    }

    class SolicitudEntrega {
        String idSolicitud
        String tipoSangre
        int volumenRequeridoML
        Date fechaSolicitud
        String estado
    }

    class Despacho {
        String idDespacho
        Date fechaEnvio
        Date fechaRecepcion
        String estadoEnvio
    }

    %% Asociaciones, Agregaciones y Composiciones con Multiplicidades en ambos extremos
    Donante "1" -- "0..*" Donacion
    PersonalBanco "1" -- "0..*" Donacion
    Donacion "1" *-- "1..*" MuestraSangre : Composición
    BancoDeSangre "1" o-- "0..*" MuestraSangre : Agregación
    Hospital "1" o-- "1..*" PersonalHospital : Agregación
    PersonalHospital "1" -- "0..*" SolicitudEntrega
    SolicitudEntrega "0..1" -- "1..*" MuestraSangre
    SolicitudEntrega "1" -- "0..1" Despacho
```
