<script setup>
import { ref } from "vue";

let id = 0
const todos = ref([
    { id: id++, work: "homework", completed: false },
    { id: id++, work: "cooking", completed: false },
    { id: id++, work: "laundry", completed: false },
]);

const newTodo = ref("");

const addTodo = () => {
    let todoObj = {
        id: id++,
        work: newTodo.value,
        completed: false,
    };
    // Avoid adding empty or whitespace-only todos
    if (todoObj.work && todoObj.work.trim().length > 0) {
        todos.value.push(todoObj);
        // Reset input after successful add
        newTodo.value = "";
    }
}

const removeTodo = (idToRemove) => {
    todos.value = todos.value.filter(t => t.id !== idToRemove);
}

const toggleDone = (idToToggle) => {
    const todo = todos.value.find(t => t.id === idToToggle);
    if (todo) {
        todo.completed = !todo.completed;
    }
}
</script>

<template>
        <div class="todo">
                <h1 class="todo__title">My Todo List</h1>
                <div class="todo__input">
                        <input class="field" placeholder="Add a task..." v-model="newTodo" />
                        <button class="btn btn--primary" @click="addTodo">Add</button>
                </div>
                <ul class="todo__list">
                        <li v-for="todo in todos" :key="todo.id" class="todo__item">
                                <label class="todo__label">
                                        <input type="checkbox" v-model="todo.completed" />
                                        <span :class="{ completed: todo.completed }">{{ todo.work }}</span>
                                </label>
                                <button class="btn btn--icon" aria-label="Remove" title="Remove" @click="removeTodo(todo.id)">✕</button>
                        </li>
                </ul>
        </div>
</template>

<style scoped>
.todo {
    max-width: 520px;
    margin: 24px auto;
    padding: 16px;
    background: #f9fafb; /* light mode background */
    color: #111827;      /* dark text color */
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.04);
}
.todo__title {
    margin: 0 0 12px;
    font-size: 20px;
    font-weight: 600;
}
.todo__input {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
}
.field {
    flex: 1;
    padding: 10px 12px;
    border: 1px solid #d1d5db;
    border-radius: 8px;
    font-size: 14px;
}
.field:focus {
    outline: none;
    border-color: #3b82f6;
    box-shadow: 0 0 0 3px rgba(59,130,246,0.15);
}
.btn {
    padding: 8px 12px;
    border: 1px solid transparent;
    border-radius: 8px;
    background: #f3f4f6;
    cursor: pointer;
    font-size: 14px;
}
.btn--primary {
    background: #3b82f6;
    color: #ffffff;
}
.btn--icon {
    width: 32px;
    height: 32px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
}
.todo__list {
    list-style: none;
    padding-left: 0;
    margin: 0;
}
.todo__item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 8px 0;
    border-bottom: 1px solid #f1f5f9;
}
.todo__label {
    display: inline-flex;
    align-items: center;
    gap: 10px;
}
.completed {
    text-decoration: line-through;
    color: #374151; /* darker grey for completed */
}
</style>