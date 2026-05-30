<script>
import AnimalsFilter from './AnimalsFilter.vue'
import AnimalCard from './AnimalCard.vue'

export default {
  components: {
    AnimalsFilter,
    AnimalCard,
  },
  data() {
    return {
      animals: [
        {
          name: 'Лев',
          type: 'Млекопитающие',
          description: 'Крупный хищник семейства кошачьих. Обитает в саванне.',
          age: 8,
          popular: true,
        },
        {
          name: 'Голубь',
          type: 'Птица',
          description: 'Городская птица, узнаётся по характерному воркованию.',
          age: 3,
          popular: false,
        },
        {
          name: 'Макака',
          type: 'Млекопитающие',
          description: 'Общительная обезьяна, любит играть с посетителями.',
          age: 5,
          popular: true,
        },
        {
          name: 'Слон',
          type: 'Млекопитающие',
          description: 'Самое крупное наземное животное в зоопарке.',
          age: 15,
          popular: true,
        },
        {
          name: 'Рыба меч',
          type: 'Рыба',
          description: 'Быстрая рыба с длинным рострумом, живёт в аквариуме.',
          age: 2,
          popular: false,
        },
      ],
      selectedType: 'all',
      showAddForm: false,
      newAnimalName: '',
      newAnimalType: 'Птица',
    }
  },
  computed:
  {
    filterAnimals()
    {
      if ( this.selectedType == 'all' )
      {
        return this.animals
      }
      else
      {
        const result = []
        for ( let i = 0; i < this.animals.length; i++ )
      {
        if ( this.animals[i].type == this.selectedType )
      {
        result.push(this.animals[i])
      }
      }
      return result
      }
    }
  }
}
</script>

<template>
  <section id="animals" class="bg-body-tertiary py-5">
    <div class="container">
      <h2 class="pb-2 border-bottom">Наши питомцы</h2>

      <AnimalsFilter />

      <button type="button" class="btn btn-primary me-2">Добавить животное</button>
      <button type="button" class="btn btn-secondary me-2">Удалить последнего (pop)</button>
      <button type="button" class="btn btn-outline-danger mb-4">Удалить первого (splice)</button>

      <div class="card mb-4">
        <div class="card-body">
          <h5 class="card-title">Новое животное</h5>
          <div class="mb-3">
            <label for="new-animal-name" class="form-label">Имя</label>
            <input id="new-animal-name" type="text" class="form-control" />
          </div>
          <div class="mb-3">
            <label for="new-animal-type" class="form-label">Тип</label>
            <select id="new-animal-type" class="form-select">
              <option value="mammal">Млекопитающее</option>
              <option value="bird">Птица</option>
              <option value="reptile">Рептилия</option>
              <option value="fish">Рыба</option>
            </select>
          </div>
          <button type="button" class="btn btn-primary">Сохранить</button>
        </div>
      </div>

      <div class="row g-4">
        <AnimalCard
        v-for="animal in filterAnimals"
        :key="animal.name"
        :animal="animal"
        />

      </div>
    </div>
  </section>
</template>
