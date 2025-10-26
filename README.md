# Proyecto.-Base-de-Datos-en-MySQL_S8
MYSQL - ER - PLATAFORMA DE MUSICA

CREATE DATABASE musica_platform;
USE musica_platform;

CREATE TABLE grupo (
    id_grupo INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    fecha_cre DATE NOT NULL,
    componente VARCHAR(255),
    n_vices INT DEFAULT 0
);

CREATE TABLE album (
    id_album INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    fecha_pub DATE,
    num_canciones INT DEFAULT 0,
    id_grupo INT NOT NULL,
    FOREIGN KEY (id_grupo) REFERENCES grupo(id_grupo) ON DELETE CASCADE
);

CREATE TABLE cancion (
    id_cancion INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    descarga BOOLEAN DEFAULT FALSE,
    stream BIGINT DEFAULT 0
);

CREATE TABLE usuario (
    id_usuario INT AUTO_INCREMENT PRIMARY KEY,
    correo VARCHAR(255) UNIQUE NOT NULL,
    fecha_alta DATE NOT NULL,
    cuota DECIMAL(10,2) DEFAULT 0.00,
    fecha_fin DATE
);

CREATE TABLE album_cancion (
    id_album INT,
    id_cancion INT,
    PRIMARY KEY (id_album, id_cancion),
    FOREIGN KEY (id_album) REFERENCES album(id_album) ON DELETE CASCADE,
    FOREIGN KEY (id_cancion) REFERENCES cancion(id_cancion) ON DELETE CASCADE
);

CREATE TABLE usuario_cancion (
    id_usuario INT,
    id_cancion INT,
    fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id_usuario, id_cancion, fecha),
    FOREIGN KEY (id_usuario) REFERENCES usuario(id_usuario) ON DELETE CASCADE,
    FOREIGN KEY (id_cancion) REFERENCES cancion(id_cancion) ON DELETE CASCADE
);

INSERT INTO grupo (nombre, fecha_cre, componente, n_vices) VALUES
('Coldplay', '1996-01-01', 'Chris Martin, Jonny Buckland, Guy Berryman, Will Champion', 5),
('The Beatles', '1960-01-01', 'John Lennon, Paul McCartney, George Harrison, Ringo Starr', 12);

INSERT INTO album (titulo, fecha_pub, num_canciones, id_grupo) VALUES
('A Head Full of Dreams', '2015-12-04', 11, 1),
('Abbey Road', '1969-09-26', 17, 2);

INSERT INTO cancion (titulo, descarga, stream) VALUES
('Adventure of a Lifetime', TRUE, 1500000),
('Hymn for the Weekend', TRUE, 2000000),
('Come Together', TRUE, 1800000),
('Here Comes the Sun', TRUE, 2200000);

INSERT INTO album_cancion (id_album, id_cancion) VALUES
(1, 1), (1, 2), (2, 3), (2, 4);

INSERT INTO usuario (correo, fecha_alta, cuota, fecha_fin) VALUES
('usuario1@email.com', '2024-01-15', 9.99, '2024-12-31'),
('usuario2@email.com', '2024-02-20', 4.99, '2024-11-30');

INSERT INTO usuario_cancion (id_usuario, id_cancion) VALUES
(1, 1), (1, 2), (2, 3), (2, 4);

CREATE VIEW vista_canciones_populares AS
SELECT 
    c.titulo AS cancion,
    g.nombre AS grupo,
    a.titulo AS album,
    c.stream AS reproducciones
FROM cancion c
LEFT JOIN album_cancion ac ON c.id_cancion = ac.id_cancion
LEFT JOIN album a ON ac.id_album = a.id_album
LEFT JOIN grupo g ON a.id_grupo = g.id_grupo
ORDER BY c.stream DESC;

CREATE VIEW vista_usuarios_activos AS
SELECT 
    u.correo AS usuario,
    c.titulo AS cancion_escuchada,
    uc.fecha AS fecha_reproduccion
FROM usuario u
JOIN usuario_cancion uc ON u.id_usuario = uc.id_usuario
JOIN cancion c ON uc.id_cancion = c.id_cancion
WHERE u.fecha_fin >= CURDATE();

CREATE VIEW vista_albumes_completos AS
SELECT 
    a.titulo AS album,
    a.fecha_pub,
    a.num_canciones,
    g.nombre AS grupo,
    g.fecha_cre AS fecha_creacion_grupo
FROM album a
JOIN grupo g ON a.id_grupo = g.id_grupo;

SHOW TABLES;

SELECT * FROM vista_canciones_populares;

SELECT titulo, stream
FROM cancion
WHERE stream > (SELECT AVG(stream) FROM cancion);
