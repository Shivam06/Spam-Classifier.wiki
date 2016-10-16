<h2>Welcome to the Spam-Classifier wiki!</h2>
<br/>
<p>Here I have trained a spam classifier. <b>Support Vector Machine</b> has been used to solve this binary classification problem. 6000 mails were taken from website - <a href = "https://spamassassin.apache.org/publiccorpus/">Spam Assasin</a>. Out of these, equal numbers of them were spams as well as hams. I have used <a href = "http://scikit-learn.org/stable/">Scikit learn</a> machine learning library in Python for the same.</p>

Steps Involved : 
<ul>
<li> Collected the mails from the given website - <a href = "https://spamassassin.apache.org/publiccorpus/">Spam Assasin</a></li>
<li> Processed all the mails and used all the words occuring in the mails for more than a cutoff limit = 7(hyperparameter) as features and stored them in <a href = "#">vocab2.txt</a> (17000+ features).</li>
<li> Now processed the mails and created the feature matrix and output vector for all the mails depending on whether the words of vocabulary list occured in the mail or not (1 if did else 0).</li>
<li> Split the data into training (50%) and validation set (25%) and test data (20%).</li>
<li> Trained the model using SVM, chosing the hypermaters using cross validation set.</li>
<li>Test accuracy on test set. Came out to be 99.16%.</li>
</ul>
