![image](https://user-images.githubusercontent.com/95906986/212937898-158f5f97-555a-426b-b462-d3a090ee51c8.png)


La base de dades "Enquesta professors" està dissenyada per emmagatzemar informació relacionada amb enquestes per professors. Conté diverses taules que es relacionen entre si per emmagatzemar informació d'usuaris, preguntes, opcions, enquestes, respostes i les relacions entre elles.

La taula "usuaris" emmagatzema informació dels usuaris, com el seu nom d'usuari (en el nostre cas és el correu electrònic), la contrasenya i el seu rol en la plataforma.

La taula "tipus_pregunta" emmagatzema els diferents tipus de preguntes disponibles en la plataforma.

La taula "opcions" emmagatzema les opcions de cada pregunta.

La taula "pregunta" emmagatzema informació sobre les preguntes, com el seu text, tipus, opcions i l'usuari que l'ha creat.

La taula "enquesta" emmagatzema informació sobre les enquestes, com el seu títol, descripció, creador, professors vinculats a l'enquesta, data d'inici, data final i data de creació.

La taula "resposta" emmagatzema les respostes donades per a cada pregunta en una enquesta específica.

La taula "enquesta_pregunta" emmagatzema les relacions entre les enquestes i les preguntes.

La taula "enquesta_professor" emmagatzema les relacions entre les enquestes i els professors vinculats.