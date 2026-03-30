library(plot3D)
library(scatterplot3d)
library(readxl)
library(MASS)
library(dplyr)
library(cluster)
library(RColorBrewer)
library(mclust)

#### Project 4: Ixmør Segmentation ####

# Load dataset
ixmor.df <- read.csv(file.choose())
str(ixmor.df)
summary(ixmor.df)
# Clean data: keep only valid responses (1 to 7 range)
ixmor.df <- ixmor.df %>%
  filter(Taste >= 1 & Taste <= 7,
         Fattiness >= 1 & Fattiness <= 7)

# Ensure all clustering variables are strictly within the 1-7 scale
ixmor.df <- ixmor.df %>%
  filter(if_all(6:12, ~ .x >= 1 & .x <= 7))

# Check remaining sample size after cleaning
nrow(ixmor.df)

# Quick data overview
summary(ixmor.df)


#### Hierarchical Clustering ####

# Standardize clustering variables (columns 6 to 12)
ixmor2.df <- ixmor.df
ixmor2.df[,6:12] <- data.frame(scale(ixmor.df[,6:12]))

# Calculate distances
ixmor2.dist <- daisy(ixmor2.df[,c(6:12)])

# Try different linkage methods
ixmor2a.hc <- hclust(ixmor2.dist, method="single")
plot(ixmor2a.hc, main="Single Linkage")
ixmoraggloa <- cbind(as.data.frame(ixmor2a.hc[1]),as.data.frame(ixmor2a.hc[2]))

ixmor2b.hc <- hclust(ixmor2.dist, method="complete")
plot(ixmor2b.hc, main="Complete Linkage")
ixmoragglob <- cbind(as.data.frame(ixmor2b.hc[1]),as.data.frame(ixmor2b.hc[2]))

ixmor2c.hc <- hclust(ixmor2.dist, method="average")
plot(ixmor2c.hc, main="Average Linkage")
ixmoraggloc <- cbind(as.data.frame(ixmor2c.hc[1]),as.data.frame(ixmor2c.hc[2]))

ixmor2d.hc <- hclust(ixmor2.dist, method="centroid")
plot(ixmor2d.hc, main="Centroid Linkage")
ixmoragglod <- cbind(as.data.frame(ixmor2d.hc[1]),as.data.frame(ixmor2d.hc[2]))

ixmor2e.hc <- hclust(ixmor2.dist, method="ward.D2")
plot(ixmor2e.hc, main="Ward's Method")
ixmoraggloe <- cbind(as.data.frame(ixmor2e.hc[1]),as.data.frame(ixmor2e.hc[2]))

# Build scree plot for Ward's method (dynamic approach based on valid rows)
n_merges <- nrow(ixmoraggloe)
start_row <- n_merges - 14

ixmorscreee <- sort(ixmoraggloe[start_row:n_merges, c(3)], decreasing = TRUE)
plot(ixmorscreee, type="l", col="red", lwd=5, xlab="clusters", ylab="Cluster distance", main="Scree Plot Ward", xaxt="n")
axis(1, at=seq(1,15,by = 1))


# Cut dendrogram into 3 clusters
plot(ixmor2e.hc, main="Ward's Dendrogram - 3 Clusters")
rect.hclust(ixmor2e.hc, k=3, border="red")

# Cut dendrogram into 3 clusters
plot(ixmor2e.hc, main="Ward's Dendrogram - 6 Clusters")
rect.hclust(ixmor2e.hc, k=4, border="red")

ixmor2e.hc.segment <- cutree(ixmor2e.hc, k=3)      # membership vector
table(ixmor2e.hc.segment)

# Extract cluster centers to use as seeds for K-Means
seg.summ <- function(data , groups) {aggregate(data , list(groups), function(x) mean(as.numeric(x)))}
ixmor2e3.hc.means <- seg.summ(ixmor2.df[,c(6:12)], ixmor2e.hc.segment)


#### K-Means Clustering ####

# Run K-Means using Ward's seeds
kmeanstart <- ixmor2e3.hc.means[,c(2:8)]

set.seed(12345) # Set seed for reproducibility
ixmor2.k3 <- kmeans(ixmor2.df[,c(6:12)], kmeanstart)

# Check cluster sizes
table(ixmor2.k3$cluster)

# Check original means to profile segments
seg.summ(ixmor.df[,c(6:12)], ixmor2.k3$cluster)

# Visualize clusters with PCA 
ixmor2.k3.segment <- ixmor2.k3$cluster
pca <- prcomp(ixmor2.df[,c(6:12)])
pca_scores <- predict(pca, ixmor2.df[,c(6:12)])
plot(pca_scores[, 1], pca_scores[, 2], col = ixmor2.k3.segment, pch = 16, cex = 2,
     xlab = "PC1", ylab = "PC2", main = "Cluster Plot with PCA Dimensions")


#### Demographic Profiling ####

clusmember <- as.factor(ixmor2.k3.segment)
ixmor2eaovbase <- cbind(clusmember, ixmor.df)

# ANOVA for Age
ixmor_age.aov <- aov(Age ~ clusmember, data = ixmor2eaovbase)
summary(ixmor_age.aov)
TukeyHSD(ixmor_age.aov)

# Chi-Square for Gender
ixmor.freq.gender <- table(clusmember, ixmor.df[,c(2)])
ixmor.freq.gender
ixmor.chisq.gender <- chisq.test(ixmor.freq.gender)
ixmor.chisq.gender

# Chi-Square for Area
ixmor.freq.area <- table(clusmember, ixmor.df[,c(5)])
ixmor.freq.area
ixmor.chisq.area <- chisq.test(ixmor.freq.area)
ixmor.chisq.area


#### Model-Based Clustering (Mclust) ####

# Run basic mclust to see density plot
mod_ixmor <- densityMclust(ixmor2.df[,c(6:12)])
summary(mod_ixmor)
plot(mod_ixmor, what = "density", type = "persp", col=brewer.pal(10,"Spectral"))

# Check BIC for up to 9 clusters
mclustBIC(ixmor2.df[,c(6:12)])

# Force 3 clusters to compare with K-Means
ixmor2.mc3 <- Mclust(ixmor2.df[,c(6:12)], G=3, modelName = "EEV")
summary(ixmor2.mc3)

# Check Mclust profiles
seg.summ(ixmor.df[,c(6:12)], ixmor2.mc3$class)
