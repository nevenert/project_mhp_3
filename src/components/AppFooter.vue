<template>
  <footer id="contacts" class="bg-dark text-white py-5">
    <div class="container">
      <div class="row g-4">
        <div class="col-md-5">
          <h5>Контакты</h5>
          <ul class="list-unstyled">
            <li class="mb-2">г. Москва, ул. Зоологическая, 1</li>
            <li class="mb-2">+7 (495) 123-45-67</li>
            <li class="mb-2">info@zoo-example.ru</li>
            <li>Ежедневно 9:00 — 20:00</li>
          </ul>
        </div>
        <div class="col-md-7">
          <form>
            <div class="mb-3">
              <label for="contact-name" class="form-label">Имя</label>
              <input id="contact-name" type="text" class="form-control" />
            </div>
            <div class="mb-3">
              <label for="contact-email" class="form-label">Email</label>
              <input id="contact-email" type="email" class="form-control" />
            </div>
            <div class="mb-3">
              <label for="contact-message" class="form-label">Сообщение</label>
              <textarea id="contact-message" class="form-control" rows="3"></textarea>
            </div>
            <button type="submit" class="btn btn-primary">Отправить</button>
          </form>
        </div>
      </div>
      <hr />
      <p class="text-center text-secondary mb-0 small">© 2026 Зоопарк</p>
    </div>
  </footer>
</template>
