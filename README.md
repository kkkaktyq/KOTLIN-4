import kotlinx.coroutines.*

suspend fun verifierDisponibilite() {
    println("Vérification des ingrédients...")
    delay(2000L)
    println(" Ingrédients disponibles.")
}

suspend fun preparerCommande() {
    println("Préparation de la commande...")
    delay(5000L)
    println(" Commande prête.")
}

suspend fun livrerRepas() = withContext(Dispatchers.IO) {
    println(" Livraison du repas...")
    delay(3000L) // Simule une tâche de 3 secondes
    println("Repas livré.")
}

fun main() = runBlocking {
    println("Démarrage du traitement de la commande\n")


    val dispoJob = launch { verifierDisponibilite() }
    dispoJob.join()

    val prepJob = launch { preparerCommande() }
    prepJob.join()


    val livraisonJob = launch { livrerRepas() }
    livraisonJob.join()

    println("\n Commande terminee avec succès ")
}
