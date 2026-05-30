<script>

export default
{
  props:
  {
    animal:
    {
      type: Object,
      required: true
    }
  }
}
</script>
<template>
  <div class="col-12 col-md-6 col-lg-4">
    <div class="card h-100">
      <img
        src=""
        class="card-img-top"
        :alt="animal.name"
        :title="animal.description"
      />
      <div class="card-body">
        <h5 class="card-title">{{ animal.name }}</h5>
        <h6 class="card-subtitle mb-2 text-body-secondary">{{ animal.type }}</h6>
        <p class="card-text">{{ animal.description }}</p>
        <p class="card-text">
          <small class="text-body-secondary">{{ animal.age }}</small>
        </p>
        <p class="card-text" v-if="animal.popular">Это животное пользуется популярностью</p>
      </div>
      <div class="card-footer">
        <a href="#animals" class="btn btn-primary">Подробнее</a>
      </div>
    </div>
  </div>
</template>
