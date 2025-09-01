<template>

<div class="dark-background">

<div id="app" class=' ' style="display: flex;

justify-content: center; 
align-items: center; 

">

  <!-- <div>
    <button class="btn" style="btn">
  Регистрация
</button>
  </div> -->


   
  

<div class="" style="
justify-content: center; 
align-items: center; 
flex-wrap: wrap;
display: flex;              
flex-direction: column;    
gap: 10px; 

">

  <div class="" style="display: flex;
  ">

    <!-- <label>
      Строк: 
      <input type="number" v-model.number="rows" min="1" />
    </label>
    <label>
      Столбцов: 
      <input type="number" v-model.number="cols" min="1" />
    </label>
    -->
    <!-- Отображение сетки как таблицы -->
    <div v-if="grid.length">
      <table  style="border-collapse: collapse; margin-top: 30px; font-size: 35px;  border: 3px solid black;">
        <tr v-for="(row, rowIndex) in grid" :key="rowIndex">
          <td 
            v-for="(cell, cellIndex) in row" 
            :key="cellIndex" 
            :class="{
              green: matchedRows.includes(rowIndex),
              red: !matchedRows.includes(rowIndex)
            }"
            style="padding: 8px; text-align: center;"
          >
            {{ cell }}
          </td>
        </tr>
      </table>
    </div>

  </div>



  <div class="" style="display: flex; align-items: center;">
    
    <div style="font-size: 15px; padding-right: 20px;"  class="">Баланс: {{ sumWIN }} $</div>
<div class="" style="font-size: 25px; padding-right: 25px ; ">ВЫЙГРЫШ: {{ win }} $</div>
    <label style="
    
    justify-content: center; 
align-items: center; 
flex-wrap: wrap;
display: flex;    
    font-size: 25px;
    "> 
      Ставка: 

        <input type="number" step="10" v-model.number="stavka" class="custom-input" min="1"style="
      border: none;
      font-size: 25px;
       background-color:#2c2c2c ;
        color: rgb(207, 207, 67);

      " >
    
    </label>
    <div class="" style="display: flex; align-items: center; justify-content: center;">
    <button @click="generateRandomGrid" style=" background-color:#2c2c2c ; border: none; font-size: 35px; cursor: pointer;">🔄</button>
    </div>
    </div>




</div>



</div>






    <div class=""
 style="
  display: flex;
  align-items: flex-end;
  justify-content: flex-end;
  
  "
>
  <img @click="zpM" style="
  cursor: pointer;
  width: 15%;
  height: 15%;
 " src="D:/KAZIK/vue-project/src/assets/credit-card_10272001.png" alt="">
</div>

</div>


</template>

<script setup>

import { ref, onMounted  } from 'vue';

// Настройки сетки
const rows = ref(4); // Количество строк
const cols = ref(5); // Количество столбцов
const grid = ref([]); // Вложенный массив (сетка)
const stavka = ref(10);
const win = ref(0);
const sumWIN = ref(100); // Начальный баланс
const matchedRows = ref([]); // Индексы строк с совпадениями

function zpM(){
  alert('Украл 100$ ')
  sumWIN.value += 100;

}

// Функция для генерации случайной сетки
function generateRandomGrid() {

  if(sumWIN.value < 0){
    alert('БОМЖАРА ВЫШЕЛ!!!!');
    return ;
  }

  const newGrid = [];

  // Создание вложенного массива с случайными числами (0–9)
  for (let i = 0; i < rows.value; i++) {
    const row = [];
    for (let j = 0; j < cols.value; j++) {
      let w = (Math.floor(Math.random() * 9)); // 0–9

      switch (w) {
  case 0:
    row.push("🍏")
    break;
  case 1:
    row.push("🍇")
    break;
  case 2:
    row.push("🍈")
    break;
  case 3:
    row.push("🍉")
    break;
  case 4:
    row.push("🍊")
    break;
  case 5:
    row.push("🍋")
    break;
  case 6:
    row.push("🍌")
    break;
  case 7:
    row.push("🍍")
    break;
  case 8:
    row.push("🥭")
    break;
  case 9:
    row.push("🍎")
    break;
  default:
   
}
    

    
    }
    newGrid.push(row);
  }

  // Обновление реактивного массива
  grid.value = newGrid;

  // Проверка строк на совпадения (минимум 3 одинаковых значения)
  matchedRows.value = [];
  let totalMultiplier = 0;

  for (let r = 0; r < grid.value.length; r++) {
    const row = grid.value[r];
    const counts = {};
    
    // Подсчёт частоты каждого значения
    for (let c = 0; c < row.length; c++) {
      const val = row[c];
      counts[val] = (counts[val] || 0) + 1;
    }

    // Нахождение максимальной частоты
    const maxCount = Math.max(...Object.values(counts));
    
    // Определяем множитель по количеству совпадений
    let rowMultiplier = 0;
    if (maxCount >= 3) {
      if (maxCount === 3) {
        rowMultiplier = 2.5;
      } else if (maxCount >= 4) {
        rowMultiplier = 3.5;
      } else if(maxCount >= 5) {
        rowMultiplier = 4.5;
      }
      matchedRows.value.push(r);
      totalMultiplier += rowMultiplier;
    }
  }

  // Рассчёт выигрыша
  win.value = totalMultiplier * stavka.value;

  // Обновление общего баланса
  if (win.value === 0) {
    sumWIN.value -= stavka.value; // Проигрыш
  } else {
    sumWIN.value += win.value; // Выигрыш
  }
}



onMounted(() => {
  console.log('Сайт загружен! Скрипт запущен.');
  generateRandomGrid(); // Запуск генерации случайной сетки
  // Здесь можно вызывать другие функции
});


</script>

<style scoped>












body{
    margin: 0px;
    padding: 0px;
    
}

.dark-background-low {
  background-color: #2c2c2c; /* Черный цвет */
   /* Заполнение высоты экрана */
  margin: 0;
  padding: 0;
  color: rgb(207, 207, 67);
}

.dark-background {
  background-color: #2c2c2c; /* Черный цвет */
  height: 100vh; /* Заполнение высоты экрана */
  margin: 0;
  padding: 0;
  color: rgb(207, 207, 67);
}


.green {
  background-color: #c8e6c9;
  color: black;
}

.red {
  background-color: #ffcdd2;
  color: black;
}
.template{
  background-color: #000;
}


.btn {
  font-size: 0.8rem;
  padding: 1rem 2rem;
  border: none;
  outline: none;
  border-radius: 0.4rem;
  cursor: pointer;
  text-transform: uppercase;
  background-color: rgb(14, 14, 26);
  color: rgb(234, 234, 234);
  font-weight: 700;
  transition: 0.6s;
  box-shadow: 0px 0px 60px #1f4c65;
  -webkit-box-reflect: below 10px linear-gradient(to bottom, rgba(0,0,0,0.0), rgba(0,0,0,0.4));
}

.btn:active {
  scale: 0.92;
}

.btn:hover {
  background: rgb(2,29,78);
  background: linear-gradient(270deg, rgba(2, 29, 78, 0.681) 0%, rgba(31, 215, 232, 0.873) 60%);
  color: rgb(4, 4, 38);
}



.custom-input {
  max-width: 150px;
      outline: none;
      border: none;
      border-bottom: 2px solid transparent;
      padding: 10px 0;
      font-size: 16px;
      width: 300px;
      position: relative;
      text-align: right;
    }

    .custom-input::after {
      content: '';
      position: absolute;
      left: 0;
      right: 0;
      bottom: 0;
      height: 2px;
      background-color: #000;
      pointer-events: none;
    }

    .custom-input:focus::after {
      background-color: #4CAF50;
      height: 3px;
      transition: height 0.3s ease;
    }

</style>
