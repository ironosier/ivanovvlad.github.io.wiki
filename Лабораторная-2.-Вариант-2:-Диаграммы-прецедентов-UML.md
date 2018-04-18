# Вариант 2: Диаграммы прецедентов UML

[Иванов В. А. ИДБ-14-13](https://github.com/ironosier/ivanovvlad.github.io)

Диаграммы вариантов использования предназначены для упрощения взаимодействия с будущими пользователями системы, с клиентами, и особенно пригодятся для определения необходимых характеристик системы. Она описывает функциональное назначение системы, то есть то, что система должна делать. Проектируемая система представляется в виде множества сущностей (**актеров**), взаимодействующих с системой с помощью **вариантов использования**. При этом актером (actor) или действующим лицом называется любая сущность, взаимодействующая с системой извне (человек, техническое устройство, программа или другая система). Вариант использования (use case) служит для описания сервисов, которые система предоставляет актеру. Каждый вариант использования определяет набор действий, совершаемый системой при диалоге с актером.

Темой для индивидуального задания была выбрана **информационная система почтовой службы**. 

![](https://github.com/ironosier/ivanovvlad.github.io/blob/master/uml.png)

## [UML JSON](https://github.com/ironosier/ivanovvlad.github.io/blob/master/UML.json)
Вышеуказанная диаграммы прецедентов UML представлена в формате JSON. 

        {
          "UML": {
            "Actors": [
              {
                "id": 1,
                "value": "Клиент",
                "UseCases": [
                  {
                    "id ": "3",
                    "value": "Передача посылки кассиру"
                  },
                  {
                    "id ": "4",
                    "value": "Принятие посылки от курьера"
                  }
                  ,
                  {
                    "id ": "5",
                    "value": "Принятие посылки от курьера"
                  }
                ]
              },
              {
                "id": 2,
                "value": "Кассир",
                "UseCases": [
                  {
                    "id ": "6",
                    "value": "Выписывание посылки"
                  },
                  {
                    "id ": "7",
                    "value": "Передача посылки на склад"
                  }
                ]
              },
              {
                "id": 3,
                "value": "Работник склада",
                "UseCases": [
                  {
                    "id ": "8",
                    "value": "Принятие посылки"
                  },
                  {
                    "id ": "9",
                    "value": "Изменение места посылки на складе"
                  },
                  {
                    "id ": "10",
                    "value": "Изменение времени и даты получения посылки"
                  }
                ]
              },
              {
                "id": 4,
                "value": "Курьер",
                "UseCases": [
                  {
                    "id ": "11",
                    "value": "Получение информации о доставках"
                  },
                  {
                    "id ": "12",
                    "value": "Доставка"
                  },
                  {
                    "id ": "13",
                    "value": "Изменение времени выдачи"
                  }
                  ,
                  {
                    "id ": "14",
                    "value": "Изменение места посылки на складе на DA"
                  }
                ]
              },
              {
                "id": 5,
                "value": "Менеджер",
                "UseCases": [
                  {
                    "id ": "15",
                    "value": "Получение информации о сотрудниках"
                  },
                  {
                    "id ": "16",
                    "value": "Назначение смен"
                  }
                ]
               }
            ]
          }
        }

## [Actor JAVA](https://github.com/ironosier/ivanovvlad.github.io/blob/master/Actor.java)


          public class Actor {
          int id;
          String value;
          UseCases[] useCases;
          
          public int getId() {
            return id;
          }
          public void setId(int id) {
            this.id = id;
          }
          public String getValue() {
            return value;
          }
          public void setValue(String value) {
            this.value = value;
          }
          public UseCases[] getUseCases() {
            return useCases;
          }
          public void setUseCases(UseCases[] useCases) {
            this.useCases = useCases;
          }
          @Override
          public String toString() {
            return "Actor [id=" + id + ", value=" + value + "]";
          }
        }


## UNIT test UML с помощью JUNIT 

        @Test
        private void testUML() {
          Assert.AssertEquals(Actor[] actors, UMLjson);
        }

## [Package JSON](https://github.com/ironosier/ivanovvlad.github.io/blob/master/package.json)

Как видно из вышепредставленной диаграммы, **основная сущность в почтовой службе - это посылка**. Ее и будем представлять как объект для моделирования. 

         {
          "id": "be56a634-ce5d-4946-be31-9757c064faf3",
          "description": "Посылка обычная",
          "sender": {
            "name": "Иванов Иван Иванович",
            "address": "г. Москва ул. Пушкина д. Колотушкина кв 666"
          },
          "recipient": {
            "name": "Петров Петр Петрович",
            "address": "г. Петушки ул. Ленина д.69 кв. 1337"
          },
          "packageType": 2,
          "deliveryType": 1
        }
        "id": "28ecf0c8-65c9-4651-879d-6266de2a8a77",
          "description": "Посылка необычная",
          "sender": {
            "name": "Холодкова Мелитриса Дмитриевна ",
            "address": "г. Спас-Деменск, ул. Барвихинская, дом 97, квартира 58"
          },
          "recipient": {
            "name": "Герасимова Рада Семеновна ",
            "address": "г. Чунский, ул. Академическая, дом 54, квартира 87"
          },
          "packageType": 1,
          "deliveryType": 4
        }
        "id": "be56a634-ce5d-4946-be31-9757c064faf3",
          "description": "Письмо",
          "sender": {
            "name": "Сидоров Анатолий Матвеевич",
            "address": "г. Аркадак, ул. Барклая, дом 13, квартира 166"
          },
          "recipient": {
            "name": "Осипова Пелагея Даниловна ",
            "address": "г. Суровикино, ул. Бассейная, дом 96, квартира 226"
          },
          "packageType": 3,
          "deliveryType": 1
        }

## [Package JAVA](https://github.com/ironosier/ivanovvlad.github.io/blob/master/Package.java)

        package algs;

        import java.util.UUID;

        public class Package {
          
          private UUID id;
          private String description;
          private Customer seneder;
          private Customer recipent;
          private int packageType;
          private int deliveryType;
          
          public Package(UUID id, String description, Customer seneder, Customer recipent, int packageType,
              int deliveryType) {
            super();
            this.id = id;
            this.description = description;
            this.seneder = seneder;
            this.recipent = recipent;
            this.packageType = packageType;
            this.deliveryType = deliveryType;
          }
          public UUID getId() {
            return id;
          }
          public void setId(UUID id) {
            this.id = id;
          }
          public String getDescription() {
            return description;
          }
          public void setDescription(String description) {
            this.description = description;
          }
          public Customer getSeneder() {
            return seneder;
          }
          public void setSeneder(Customer seneder) {
            this.seneder = seneder;
          }
          public Customer getRecipent() {
            return recipent;
          }
          public void setRecipent(Customer recipent) {
            this.recipent = recipent;
          }
          public int getPackageType() {
            return packageType;
          }
          public void setPackageType(int packageType) {
            this.packageType = packageType;
          }
          public int getDeliveryType() {
            return deliveryType;
          }
          public void setDeliveryType(int deliveryType) {
            this.deliveryType = deliveryType;
          }
          
          @Override
          public String toString() {
            return "Package [id=" + id + ", description=" + description + ", seneder=" + seneder + ", recipent=" + recipent
                + ", packageType=" + packageType + ", deliveryType=" + deliveryType + "]";
          }
        }

## Unit test, сделанный с помощью JUNIT. 

    @Test
    public testPackage() {
    Assert.AssertEquals(packageClass, packageJson);
    }