#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <UniversalTelegramBot.h>

// ---------------- WIFI ----------------
const char* ssid = "redmixd";
const char* password = "1234456789am";

// ---------------- TELEGRAM ----------------
#define BOTtoken "8700865685:AAH6PF-ypFy9KiQzEV5ydtrAQEyp7qKH8wI"

WiFiClientSecure client;
UniversalTelegramBot bot(BOTtoken, client);

// ---------------- SALIDAS ----------------
const int salidaDerecha = 32;
const int salidaIzquierda = 33;

// ---------------- CONFIG ----------------
const int tiempoParo = 3000; // 3 segundos

String estado = "apagado";

// ---------------- FUNCIONES ----------------
void apagarTodo() {

  digitalWrite(salidaDerecha, LOW);
  digitalWrite(salidaIzquierda, LOW);

  estado = "apagado";
}

void activarDerecha() {

  // Apaga todo primero
  digitalWrite(salidaDerecha, LOW);
  digitalWrite(salidaIzquierda, LOW);

  delay(tiempoParo);

  digitalWrite(salidaDerecha, HIGH);

  estado = "derecha";
}

void activarIzquierda() {

  // Apaga todo primero
  digitalWrite(salidaDerecha, LOW);
  digitalWrite(salidaIzquierda, LOW);

  delay(tiempoParo);

  digitalWrite(salidaIzquierda, HIGH);

  estado = "izquierda";
}

// ---------------- SETUP ----------------
void setup() {

  Serial.begin(115200);

  pinMode(salidaDerecha, OUTPUT);
  pinMode(salidaIzquierda, OUTPUT);

  apagarTodo();

  WiFi.begin(ssid, password);

  Serial.print("Conectando WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi conectado");
  Serial.println(WiFi.localIP());

  client.setInsecure();
}

// ---------------- LOOP ----------------
void loop() {

  int numNewMessages =
      bot.getUpdates(bot.last_message_received + 1);

  while (numNewMessages) {

    for (int i = 0; i < numNewMessages; i++) {

      String text = bot.messages[i].text;
      String chat_id = bot.messages[i].chat_id;

      Serial.println("Mensaje recibido: " + text);

      if (text == "/start") {

        String teclado =
          "[[\"Derecha\"],"
          "[\"Izquierda\"],"
          "[\"Apagar\"],"
          "[\"Estado\"]]";

        bot.sendMessageWithReplyKeyboard(
          chat_id,
          "CONTROL ESP32\n\nSeleccione una opcion:",
          "",
          teclado,
          true
        );
      }

      else if (text == "Derecha") {

        if (estado != "derecha") {

          bot.sendMessage(
            chat_id,
            "Apagando salidas...\nEsperando 3 segundos...\nActivando DERECHA",
            ""
          );

          activarDerecha();
        }
        else {

          bot.sendMessage(
            chat_id,
            "Ya esta en DERECHA",
            ""
          );
        }
      }

      else if (text == "Izquierda") {

        if (estado != "izquierda") {

          bot.sendMessage(
            chat_id,
            "Apagando salidas...\nEsperando 3 segundos...\nActivando IZQUIERDA",
            ""
          );

          activarIzquierda();
        }
        else {

          bot.sendMessage(
            chat_id,
            "Ya esta en IZQUIERDA",
            ""
          );
        }
      }

      else if (text == "Apagar") {

        apagarTodo();

        bot.sendMessage(
          chat_id,
          "Salidas apagadas",
          ""
        );
      }

      else if (text == "Estado") {

        bot.sendMessage(
          chat_id,
          "Estado actual: " + estado,
          ""
        );
      }
    }

    numNewMessages =
      bot.getUpdates(bot.last_message_received + 1);
  }

  delay(1000);
}
