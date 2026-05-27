from telegram.ext import Updater, CommandHandler

TOKEN = 3febe8e47b826ea1608c8349f6dc03bc
token = 8661600392:AAHqi3MSLBuvAqXRY__3rZaiMALLvIGL0zU
def start(update, context):
    update.message.reply_text("Bot online 🚀")

updater = Updater(TOKEN, use_context=True)

dispatcher = updater.dispatcher
dispatcher.add_handler(CommandHandler("start", start))

updater.start_polling()
updater.idle()
