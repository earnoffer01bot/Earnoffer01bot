import telebot

API_TOKEN = 9038958730:AAEqW5WA7FqSYH9AuZuHmG9425LlvH_Dj4w'
bot = telebot.TeleBot(API_TOKEN)

@bot.message_handler(commands=['start', 'help'])
def send_welcome(message):
    bot.reply_to(message, "হ্যালো! আমি আপনার নতুন বট।")

@bot.message_handler(func=lambda msg: True)
def echo_all(message):
    bot.reply_to(message, message.text)

bot.infinity_polling()
