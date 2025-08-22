const mongoose = require('mongoose');

mongoose.connect('mongodb:                                                                                  

const usuarioSchema = new mongoose.Schema({
  nome: String,
  email: String
});

const Usuario = mongoose.model('//localhost:27017/meubanco', { useNewUrlParser: true, useUnifiedTopology: true });

const usuarioSchema = new mongoose.Schema({
  nome: String,
  email: String
});

const Usuario = mongoose.model('Usuario', usuarioSchema);

                      
const usuario = new Usuario({ nome: '// Inserir um usuário
const usuario = new Usuario({ nome: 'João', email: 'joao@example.com' });
usuario.save((err) => {
  if (err) {
    console.log(err);
  } else {
    console.log('Usuário inserido com sucesso!');
  }
});

                   
Usuario.find({ nome: '// Buscar usuários
Usuario.find({ nome: 'João' }, (err, usuarios) => {
  if (err) {
    console.log(err);
  } else {
    console.log(usuarios);
  }
});
