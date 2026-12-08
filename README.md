
let tarefas = [];
let nomeTarefa = "";
let tarefaExistente = "";
let estado = "Pendente";

// ADICIONAR TAREFA

nomeTarefa = prompt("Digite o nome da tarefa que deseja adicionar:");

if (nomeTarefa !== null && nomeTarefa.trim() !== "") {
    tarefas.push(nomeTarefa);

    console.log("Tarefa adicionada com sucesso!");
} else {
    console.log("O nome da tarefa não pode estar vazio.");
}

// CONCLUIR TAREFA

tarefaExistente = "Estudar JavaScript";

nomeTarefa = prompt("Digite o nome da tarefa que deseja concluir:");

if (nomeTarefa === tarefaExistente) {
    estado = "Concluída";

    console.log("Tarefa concluída com sucesso!");
} else {
    console.log("Tarefa não encontrada.");
}

console.log("Estado da tarefa: " + estado);
